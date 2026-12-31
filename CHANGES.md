moodle-availability_cohort
==========================

Changes
-------

### Unreleased

* 2026-12-31 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-15 - Improvement: Fetch the available cohorts only once per form render in the restriction editor instead of running the same database query twice.

### v5.3-r2

* 2026-10-28 - Documentation: Explain in the README that the 'any cohort' restriction also considers hidden cohorts and cohorts which the editing user can't view.
* 2026-10-28 - Improvement: Apply cohort restrictions to user lists, just like group restrictions, so that users who are excluded by a cohort restriction are not listed anymore as users who can access the activity or section, for example in the assignment grading table. Users who can view hidden activities or sections are still listed.
* 2026-10-28 - Improvement: Format the cohort names in the restriction editor with the course context explicitly instead of relying on the page context.
* 2026-10-28 - Bugfix: Evaluate the 'any cohort' restriction against the course of the restricted activity or section instead of the course of the current page, so that it is not checked against the wrong cohorts on cross-course pages like the Dashboard or in scheduled tasks.
* 2026-10-28 - Bugfix: Do not silently drop cohort restrictions when restoring or duplicating a course. Restrictions on existing cohorts are always kept now, even if the restoring user can't view the cohort or the cohort's category is not a parent of the course. Restrictions on cohorts which do not exist on the target site are kept by default or removed if the new 'Clean up restrictions on restore' setting is enabled.

### v5.3-r1

* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r3

* 2026-10-10 - Bugfix: Defer the formatting of the cohort name in the restriction description with description_format_string() to avoid a '$PAGE->context was not set' debugging notice when a student opens a cohort-restricted activity directly, resolves #22.

### v5.2-r2

* 2026-07-05 - Bugfix: Optionally remove orphaned cohort restrictions when a cohort is deleted, so that affected activities and sections do not stay hidden from everyone, resolves #18.

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r2

* 2026-03-14 - Bootstrap Update: Replace custom-select class with form-select

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r2

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-81818 to remove old bootstrap classes
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r2

* 2024-10-27 - Tests: Call parent setup() function when instantiating PHPUnit tests.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-22 - Upgrade: Update Bootstrap classes for Moodle 4.4.
* 2024-08-22 - Upgrade: Replace deprecated Behat steps.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r3

* 2024-08-23 - Bugfix: Fix 'Invalid database query parameter value' exception when restoring course with 'Any cohort' restriction, thanks to mi-dave.

### v4.3-r2

* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.
* 2022-02-28 - Fix location of Bootstrap in phpunit.xml
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r1

* 2022-07-12 - Fix Behat tests which broke with Moodle 4.0.
* 2022-07-12 - Make codechecker happy again
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r3

* 2022-07-20 - Bugfix: Copying a course failed if a cohort condition was added to a activity - Credits to Andrew Hancox
* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Add Capabilities section to README.md

### v3.11-r2

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r1

* 2021-06-13 - Prepare compatibility for Moodle 3.11.
* 2021-06-13 - Added definition for a PHPUnit availability_cohort_testsuite.

### v3.10-r2

* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Fix Behat test after upstream change in cohort management (see MDL-67278 for details)
* 2021-01-09 - PHPUnit: Remove deprecated assertContains() uses on strings for Moodle 3.10 (see MDL-67673 for details)
* 2021-01-09 - Fix PHPUnit function declaration for Moodle 3.10.
* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r1

* 2020-07-16 - Prepare compatibility for Moodle 3.9.

### v3.8-r1

* 2020-02-12 - Prepare compatibility for Moodle 3.8.

### v3.7-r2

* 2019-06-26 - Fixed bug that only 25 cohorts will be displayed.

### v3.7-r1

* 2019-06-14 - Prepare compatibility for Moodle 3.7.

### v3.6-r1

* 2019-01-10 - Replaced deprecated Behat test step.
* 2019-01-09 - Check compatibility for Moodle 3.6, no functionality change.
* 2018-12-05 - Changed travis.yml due to upstream changes.

### v3.5-r3

* 2018-07-26 - Improved database query by using another function.

### v3.5-r2

* 2018-07-20 - Fixing PHPDoc errors.

### v3.5-r1

* 2018-06-27 - Initial version.
