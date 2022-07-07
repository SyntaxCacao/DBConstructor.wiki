### Version 0.1.0 (Oct 29, 2021)

Initial (pre-) release

**[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/2)**

### Version 0.2.0 (Nov 2, 2021)

* Reworked table view tab ([#55](https://github.com/SyntaxCacao/DBConstructor/issues/55), [#69](https://github.com/SyntaxCacao/DBConstructor/issues/69))
* Added dataset detail view
* Minor fixes

**Full Changelog**: [`v0.1.0...v0.2.0`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.1.0...v0.2.0) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/3)**

### Version 0.2.1 (Nov 8, 2021)

* Fixed issue in dataset detail view that caused display of wrong values
* Fixed assignee and creator filter in table view

**Full Changelog:** [`v0.2.0...v0.2.1`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.2.0...v0.2.1)

### Version 0.3.0 (Nov 25, 2021)

* Added workflows
* Existing datasets will now be revalidated when new columns are added or deleted ([#32](https://github.com/SyntaxCacao/DBConstructor/issues/32))
* Fixed revalidation of referencing datasets in cases of multiple datasets referencing the same dataset
* Fixed editing of datasets

**Full Changelog:** [`v0.2.1...v0.3.0`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.2.1...v0.3.0)

### Version [0.3.1](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.3.1) (Jan 5, 2022)

* Invalid datasets are now ignored on export
* Deleted datasets are now visible in table preview (related to [#76](https://github.com/SyntaxCacao/DBConstructor/issues/76))
* Fixed "Restore dataset" button in dataset detail view, broken by [0fef71a](https://github.com/SyntaxCacao/DBConstructor/commit/0fef71a7f351e7803131198317e21cf16dc0e550) (since 0.3.0)
* Improved the way internal API requests work ([#93](https://github.com/SyntaxCacao/DBConstructor/issues/93))

**Full Changelog**: [`v0.3.0...v0.3.1`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.3.0...v0.3.1) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/5)**

### Version [0.3.2](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.3.2) (Jan 6, 2022)

* Existing datasets will now be revalidated when column definitions change ([#32](https://github.com/SyntaxCacao/DBConstructor/issues/32))

**Full Changelog**: [`v0.3.1...v0.3.2`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.3.1...v0.3.2) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/6)**

### Version [0.3.3](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.3.3) (Jan 19, 2022)

* A default user will now be created if no users exist, so that manually inserting a first user into the database on installation is no longer necessary

**Full Changelog:** [`v0.3.2...v0.3.3`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.3.2...v0.3.3)

### Version [0.4.0](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.4.0) (Mar 12, 2022)

* Lifted requirement to only reference tables with lower position—prohibited circular references ([#108](https://github.com/SyntaxCacao/DBConstructor/issues/108), also resolved [#34](https://github.com/SyntaxCacao/DBConstructor/issues/34), [#74](https://github.com/SyntaxCacao/DBConstructor/issues/74))
* Added validity indicator to header on dataset page ([#86](https://github.com/SyntaxCacao/DBConstructor/issues/86))
* Added actual dataset deletion ([#94](https://github.com/SyntaxCacao/DBConstructor/issues/94))
* Added manual revalidation of datasets ([#83](https://github.com/SyntaxCacao/DBConstructor/issues/83))

**Full Changelog**: [`v0.3.3...v0.4.0`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.3.3...v0.4.0) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/4)**

### Version [0.4.1](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.4.1) (Mar 14, 2022)

Fixed an error in the export process caused by the previous version.

**Full Changelog**: [`v0.4.0...v0.4.1`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.4.0...v0.4.1)

### Version [0.4.2](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.4.2) (April 4, 2022)

* Fixed issue preventing workflow execution, broken by [2f9f0d1](https://github.com/SyntaxCacao/DBConstructor/commit/2f9f0d16fae8876bb7802021b2466b1e19693cd5) (since 0.4.0)
* Fixed wavy text-decoration on Chrome and iOS Safari which is used to highlight invalid input ([#62](https://github.com/SyntaxCacao/DBConstructor/issues/62))
* Changed markdown parsing process so that inline code won't be impaired by underscores or other markup characters
* Fixed issue with column name validation
* Fixed issue that caused numbers greater than -1 and smaller than 0 to not be recognized as decimal numbers when validating input

**Full Changelog**: [`v0.4.1...v0.4.2`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.4.1...v0.4.2) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/7)**

### Version [0.5.0](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.5.0) (June 7, 2022)

This update requires running the database migration process as described in the readme file.

* A new Markdown parser, which expands the range of supported functionality (e.g. nested lists, tables)
* Names and labels of projects, tables, columns, selection options, workflows and workflow steps may now be up to 64 characters long
* By default, tables are ordered alphabetically by their name—after enabling a new option now available on the project settings page, tables may now be ordered manually in the tables list (see [#74](https://github.com/SyntaxCacao/DBConstructor/issues/74))
* Table descriptions (which may be entered on the table settings page) will now be prominently displayed above all input fields when inserting data ([#18](https://github.com/SyntaxCacao/DBConstructor/issues/18))
* When editing a column, it is now possible to check a "hide in table preview" option, which may help increasing clarity when working with tables with a lot of columns
* The dropdown in the dataset view now includes a "find references" link which leads to a page showing all datasets referencing a given dataset through a relational cell ([#100](https://github.com/SyntaxCacao/DBConstructor/issues/100))
* Using the "filter" button in the dataset view, it is now possible to hide entries concerning data changes in the timeline ([#113](https://github.com/SyntaxCacao/DBConstructor/issues/113))
* Insertion instructions can now be displayed in the dataset view by clicking the book button; managers can get faster to editing a column by clicking the new pencil button in insertion, dataset and workflow execution views
* Numerous minor design improvements ([#51](https://github.com/SyntaxCacao/DBConstructor/issues/51), [#62](https://github.com/SyntaxCacao/DBConstructor/issues/62), [#102](https://github.com/SyntaxCacao/DBConstructor/issues/102))

**Full Changelog**: [`v0.4.2...v0.5.0`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.4.2...v0.5.0) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/8)**

### Version [0.5.1](https://github.com/SyntaxCacao/DBConstructor/releases/tag/v0.5.1) (July 1, 2022)

Added an option to include internal IDs in exports ([#91](https://github.com/SyntaxCacao/DBConstructor/issues/91)) and fixed minor issues.

**Full Changelog**: [`v0.5.0...v0.5.1`](https://github.com/SyntaxCacao/DBConstructor/compare/v0.5.0...v0.5.1) – **[Milestone](https://github.com/SyntaxCacao/DBConstructor/milestone/9)**