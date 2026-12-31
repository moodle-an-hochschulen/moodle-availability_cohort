moodle-availability_cohort
==========================

[![Moodle Support](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmoodle-an-hochschulen%2Fmoodle-availability_cohort%2FMOODLE_503_STABLE%2Fversion.php&search=supported%5Cs%2A%3D%5Cs%2A%28%3F%3A%5C%5B%7Carray%5Cs%2A%5C%28%29%5Cs%2A%28%5Cd%290%3F%28%5Cd%2B%29&replace=%241.%242&label=Moodle&color=orange)](#requirements)
[![Moodle Plugin CI](https://github.com/moodle-an-hochschulen/moodle-availability_cohort/actions/workflows/moodle-plugin-ci.yml/badge.svg?branch=MOODLE_503_STABLE)](https://github.com/moodle-an-hochschulen/moodle-availability_cohort/actions?query=workflow%3A%22Moodle+Plugin+CI%22+branch%3AMOODLE_503_STABLE)
[![Moodle Marketplace](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fmarketplace.moodle.com%2Fplugins%2Favailability_cohort&search=Installations%3A%5Cs%2A%28%5Cd%2B%29&replace=%241%20sites&label=Moodle%20Marketplace&color=orange)](https://marketplace.moodle.com/plugins/availability_cohort)
[![CAMP](https://camp-registry.org/badge/availability_cohort.svg)](https://camp-registry.org/plugin/availability_cohort.html)
[![MDL Shield](https://img.shields.io/endpoint?url=https%3A%2F%2Fmdlshield.com%2Fapi%2Fbadge%2Favailability_cohort)](https://mdlshield.com/plugins/availability_cohort)
[![License GPL-3.0](https://img.shields.io/github/license/moodle-an-hochschulen/moodle-availability_cohort?color=lightgrey)](https://github.com/moodle-an-hochschulen/moodle-availability_cohort/blob/main/COPYING.txt)
[![GitHub contributors](https://img.shields.io/github/contributors/moodle-an-hochschulen/moodle-availability_cohort)](https://github.com/moodle-an-hochschulen/moodle-availability_cohort/graphs/contributors)

Moodle availability plugin which lets users restrict resources, activities and sections based on cohorts.


Requirements
------------

This plugin requires Moodle 5.3+


Motivation for this plugin
--------------------------

If your teachers want to restrict activities / resources / sections in their course to a subset of the course participants and these course participants share a common cohort, this plugin is for you.

Have a look at an example:

* The Moodle instance provides cohorts for each study subject and groups all students with the same subject in the corresponding cohort.
* Tim Teacher is an editing teacher in course A.
* If Tim wants to provide activities / resources / sections only for the students of a specific study subject, for example informatics, there is no possibility to achieve this with Moodle core functionality.

With availability_cohort, Tim can do this easily. He is just able to restrict his activities / resources / sections to a certain cohort and only the members of this cohort get access to the activities / resources / sections.


Installation
------------

Install the plugin like any other plugin to folder
/availability/condition/cohort

See http://docs.moodle.org/en/Installing_plugins for details on installing Moodle plugins


Usage & Settings
----------------

After installing the plugin, it is ready to use without the need for any configuration.

Teachers (and other users with editing rights) can add the "cohort" availability condition to activities / resources / sections in their courses. While adding the condition, they have to define the cohort in which students are a member in to access the activity / resource / section.

If you want to learn more about using availability plugins in Moodle, please see https://docs.moodle.org/en/Restrict_access.

To further configure the plugin and its behaviour, please visit: Site administration -> Plugins -> Availability restrictions -> Restriction by cohort

There, you find these setting sections:

### 1. Clean up restrictions on cohort deletion

With this setting, you can control whether the plugin automatically removes all availability restrictions which require a particular cohort as soon as this cohort is deleted (see the "How this plugin works / Pitfalls" section below for details). This setting is disabled by default.

### 2. Clean up restrictions on restore

With this setting, you can control whether the plugin removes availability restrictions which require a particular cohort when a course is restored, imported or duplicated and this cohort does not exist on this site (see the "Backup & Restore" section below for details). This setting is disabled by default.


Capabilities
------------

This plugin does not add any additional capabilities.


Scheduled Tasks
---------------

This plugin does not add any additional scheduled tasks.


Message providers
-----------------

This plugin does not add any additional message providers.


Checks API
----------

This plugin does not add any additional checks to the System status page.


CLI tools
---------

This plugin does not provide any additional CLI tools.


Expert settings for config.php
------------------------------

There aren't any expert settings without GUI setting which could be defined in config.php only.


How this plugin works / Pitfalls
--------------------------------

We created this availability plugin to ease the use case which is described above. The availability plugin just checks if the user is in the given cohort and, if yes, grants access to the restricted activity.

Please note that the restriction is based on the cohort _membership_ of a user and is completely independent of any cohort _enrolment_ into the course. This means that removing a cohort's enrolment (i.e. the cohort sync enrolment method) from a course does not remove the cohort restrictions in that course - the restrictions keep working as long as the cohort and its members exist.

If a cohort is _deleted_ entirely and the "Clean up restrictions on cohort deletion" setting is enabled, the plugin removes all restrictions which require this particular cohort from the affected activities and sections. This prevents these activities and sections from staying hidden from everyone due to an orphaned restriction which can never be fulfilled anymore. As this cleanup changes existing availability restrictions in a way which can not be undone, it is disabled by default and has to be enabled explicitly on the plugin settings page. If it is disabled, an orphaned restriction remains in place and is shown as "(Missing cohort)" instead.

Please note that the restriction does not take the _visibility_ of a cohort into account, but only checks the cohort membership. When editing a restriction, the cohort selector only lists the cohorts which are visible to the editing user. However, when the restriction is evaluated, the "Any cohort" option considers all cohorts in the context of the course and all its parent contexts (i.e. the course category, its parent categories and the system context), including hidden cohorts and cohorts which the editing user is not allowed to view. This means that a user who is only a member of a hidden cohort fulfils an "Any cohort" restriction and does not fulfil a "Not any cohort" restriction. Likewise, a restriction which requires a particular cohort keeps working if this cohort is hidden later on. This is intended, as the visibility of a cohort only controls in which lists a cohort is shown to the user who manages it and is not meant to change the cohort's membership. The same rules apply to the user lists of a restricted activity or section, for example the assignment grading table, which only list the users who fulfil the restriction.


Backup & Restore
----------------

This plugin has the following support for backup & restore:

### Cohort restrictions

The cohort restrictions of activities / resources / sections are stored by Moodle core as a part of their availability settings and are included in course backups. However, as cohorts are not part of a course backup, it depends on the backup & restore case how they are handled:
* Restoring a course backup file onto the same site, importing course content from one course into another course on the same site, or copying / duplicating the course on the same site. In this case, a restriction which requires a cohort which still exists is kept as it is. A restriction which requires a cohort which has been deleted in the meantime is handled like a restriction which is restored onto another site.
* Creating a course backup file and restoring it onto another site. In this case, the required cohort does not exist on the target site and its ID might even point to an unrelated cohort. Thus, the restriction is removed if the "Clean up restrictions on restore" setting is enabled. If it is disabled, which is the default, the restriction remains in place and is shown as "(Missing cohort)". Until a cohort is selected again, a restriction which requires the cohort can not be fulfilled by anybody, whereas a restriction which requires that a user is not a member of the cohort is fulfilled by everybody. This way, a restore never silently makes an activity or section which was restricted to the members of a cohort available to everyone. In both cases, a warning is added to the restore log.

Restrictions which allow "Any cohort" do not depend on a particular cohort and are always kept as they are.


Theme support
-------------

This plugin is developed and tested on Moodle Core's Boost theme.
It should also work with Boost child themes, including Moodle Core's Classic theme. However, we can't support any other theme than Boost.


Plugin repositories
-------------------

This plugin is published and regularly updated in the Moodle plugins repository:
https://marketplace.moodle.com/plugins/availability_cohort

The latest development version can be found on Github:
https://github.com/moodle-an-hochschulen/moodle-availability_cohort


Deployment recommendations
--------------------------

Please use only the tagged releases of this plugin on your productive Moodle sites. In the Git repository, each official release has a corresponding tag.

The branches of the Git repository, namely main and the MOODLE_xxx_STABLE branches, contain the ongoing development of this plugin. We do our best to keep them in a working and production-ready state, but a commit on these branches may not have passed all automated tests yet or a backported change may contain glitches which have not been spotted yet and which need further fixing. In very rare cases, the history of a branch may even be rewritten by a force-push, which may break your deployment if you simply pull a branch.

If you deploy a tagged release instead, you can be sure that all automated tests have passed and that you deploy exactly the releases which we consider stable.


Bug and problem reports / Support requests
------------------------------------------

This plugin is carefully developed and thoroughly tested, but bugs and problems can always appear.

Please report bugs and problems on Github:
https://github.com/moodle-an-hochschulen/moodle-availability_cohort/issues

We will do our best to solve your problems, but please note that due to limited resources we can't always provide per-case support.


Security issues
---------------

Security issues are handled in a separate process and must not be reported as public issues. Please see the file SECURITY.md of this plugin for details.


Feature proposals
-----------------

Due to limited resources, the functionality of this plugin is primarily implemented for our own local needs and published as-is to the community. We are aware that members of the community will have other needs and would love to see them solved by this plugin.

Please issue feature proposals on Github:
https://github.com/moodle-an-hochschulen/moodle-availability_cohort/issues

Please create pull requests on Github:
https://github.com/moodle-an-hochschulen/moodle-availability_cohort/pulls

We are always interested to read about your feature proposals or even get a pull request from you, but please accept that we can handle your issues only as feature _proposals_ and not as feature _requests_.


Moodle release support
----------------------

Due to limited resources, this plugin is only maintained for the most recent major release of Moodle as well as the most recent LTS release of Moodle. Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.

Apart from these maintained releases, previous versions of this plugin which work in legacy major releases of Moodle are still available as-is without any further updates. The only exception are security fixes, which are backported to more Moodle releases. Please see the file SECURITY.md of this plugin for details.

There may be several weeks after a new major release of Moodle has been published until we can do a compatibility check and fix problems if necessary. If you encounter problems with a new major release of Moodle - or can confirm that this plugin still works with a new major release - please let us know on Github.

If you are running a legacy version of Moodle, but want or need to run the latest version of this plugin, you can get the latest version of the plugin, remove the line starting with $plugin->requires from version.php and use this latest plugin version then on your legacy Moodle. However, please note that you will run this setup completely at your own risk. We can't support this approach in any way and there is an undeniable risk for erratic behavior.


PHP support
-----------

This plugin is developed and primarily tested on the latest PHP version which is supported by the underlying Moodle core release.
In addition, it is automatically tested by Moodle Plugin CI on the older PHP versions which are supported by this Moodle core release.

If you are interested in the details, please have a look at the PHP versions which are tested for each Moodle core release:
https://github.com/moodle-an-hochschulen/moodle-workflows/blob/main/.github/workflows/moodle-plugin-ci.matrix/matrix.json


Upgrading from previous versions
--------------------------------

This plugin should be updatable in a straightforward way, updating from one arbitrary release to another subsequent arbitrary release.

We try to avoid breaking changes as possible. But if they cannot be avoided, they are mentioned in the CHANGES.md files. Thus, please read that file thoroughly when updating the plugin.


Translating this plugin
-----------------------

This Moodle plugin is shipped with an english language pack only. All translations into other languages must be managed through AMOS (https://lang.moodle.org) by what they will become part of Moodle's official language pack.

As the plugin creator, we manage the translation into german for our own local needs on AMOS. Please contribute your translation into all other languages in AMOS where they will be reviewed by the official language pack maintainers for Moodle.


Browser support
---------------

This plugin is mainly developed and tested on Firefox and automatically tested on Chrome.
However, it is expected to work with all browsers which are supported by Moodle core.

If spot any glitch in a particular browser, please raise a ticket on Github with screenshots and steps to reproduce.


Dark mode support
-----------------

This plugin is primarily developed on Moodle Core's light mode.
However, we do spot checks in dark mode as well and try to make sure that the Moodle user experience in dark mode is not impeded by this plugin.

If spot any glitch in dark mode which is caused by this plugin, please raise a ticket on Github with screenshots and steps to reproduce.


Right-to-left support
---------------------

This plugin has not been tested with Moodle's support for right-to-left (RTL) languages.
If you want to use this plugin with a RTL language and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Moodle Workplace™ support
-------------------------

This plugin has not been tested on [Moodle Workplace™](https://moodle.com/products/workplace).
If you want to use this plugin on Moodle Workplace™ and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Maintainers
-----------

The plugin is maintained by\
Moodle an Hochschulen e.V.


Copyright
---------

The copyright of this plugin is held by\
Moodle an Hochschulen e.V.

Individual copyrights of individual developers are tracked in PHPDoc comments and Git commits.


Initial copyright
-----------------

This plugin was initially built, maintained and published by\
Ulm University\
Communication and Information Centre (kiz)\
Kathrin Osswald

It was contributed to the Moodle an Hochschulen e.V. plugin catalogue in 2022.


Use of AI coding tools
----------------------

We would like to state that AI coding tools are used in the development and maintenance of this plugin. Their work is not necessarily marked as such, neither in the code nor in the Git commit messages or in the authorship of the Git commits.

However, all code changes, including code which was created or modified by AI coding tools, are reviewed by a human plugin maintainer.


Credits
-------

The development of this plugin was started on the Moodle DACH conference in Zurich (2018).\
The development team consisted of Kathrin Osswald and Guido Hornig.


License
-------

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the license is shipped with this plugin in the file COPYING.txt and is also available on https://www.gnu.org/licenses/gpl-3.0.html.
