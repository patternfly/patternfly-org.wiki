_Continuation of the icons process started in [PatternFly core repo](https://github.com/patternfly/patternfly/wiki/PF-Core-icons) & continued in [PatternFly React repo](https://github.com/patternfly/patternfly-react/wiki/PatternFly-React-icons)._

## Overview
- PatternFly Org builds out the website's [icons page](https://www.patternfly.org/v4/guidelines/icons), displaying a subset of all icons which are recommended for use as well as a reference table of previous icons and what we currently recommend to use in their place.

## Main file structure
- [`icons.md`](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icons.md?plain=1) contains the markdown for the icons doc page, and imports the IconsTable and IconRecommendations components which live in their own files.
- [`IconsTable.js`](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js) builds out the [main icons table](https://www.patternfly.org/v4/guidelines/icons) on the icons page.
- [`IconsRecommendations.js`](https://www.patternfly.org/v4/guidelines/icons#updated-icon-recommendations) builds out the “Updated icon recommendations” table at the bottom of the icons page.

## Detailed breakdown
- ### [IconsTable.js](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js)
  Imports 3 main variables to combine to create icons table:
  - [`icons`](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L19): All of the react icons from @patternfly/react-icons
    - Used in [buildRows function](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L128-L131) to match the current icon name with the react icon to be displayed
  - [`iconsData`](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icons.js): custom json file manually updated with the subset of icons we’d like to display in the table and the data to display in each column
    - What it is:
      - An array containing an object for each table row (aka each icon) displayed in the table
      - If multiple table rows are needed, such as for [AngleRightIcon](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icons.js#L30-L41) (multiple usages) and [BellIcon](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icons.js#L106-L130) (multiple related icons grouped together), an array of multiple objects is used in place of a single object
    - How it’s used:
      - Map through iconsData [here](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L181-L191) and save result as iconRows.
        - If array item is just an object, [build the icon row](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L118) in the table.
        - If array item is an array of objects (as with AngleRightIcon and BellIcon above), loop through each object in the array and [build row](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L118) for each, removing the border-bottom except for the final array item so each new table row appears grouped together in the table.
      - [Filter these iconRows](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L193-L204) based on search input, save as `filteredRows`.
      - [Sort these filteredRows](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L206) if user has sorted a table column.
      - Finally, flatten the `filteredRows` (they’ve remained unflattened until now to ensure sorting/filtering maintains groupings of subrows together) and [pass to the Table `rows` prop](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L247)
  - [iconUnicodes](https://github.com/patternfly/patternfly/blob/main/src/patternfly/assets/icons/iconUnicodes.json): the JSON mappings of icon names to unicodes exported from PF-Core
      - Used in `buildRows` to [match the current icon name from `iconsData` with the corresponding unicode value](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconsTable.js#L133-L135)
        - Note: Two Font Awesome icons weren’t generating unicodes in PF core, and so have unicodes manually assigned in iconsData ([one](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icons.js#L661), [two](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icons.js#L1190)).
        - This is why `buildRows` checks that a Unicode field doesn’t exist in `iconsData` first before retrieving the unicode from `iconUnicodes`.

- ### [IconsRecommendations.js](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconRecommendations.js)
  - Imports [icon-migrations.js](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/icon-migrations.js) which contains an array of objects representing each line in the table.  Each object contains an “iconType” field indicating if it is the “new” or “old” icon for the table.
  - [buildRecommendationRows](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconRecommendations.js#L86) filters the array of rows from icon-migrations based on the search term entered, [returns a new array of objects](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconRecommendations.js#L103-L107) with the old/new/iconUsage info for each table row
  - [iconRows are then built](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconRecommendations.js#L115) from the data for each table row, and sorted if required
  - Finally, these [iconRows are passed to the Table through the `rows` prop](https://github.com/patternfly/patternfly-org/blob/main/packages/v4/src/content/design-guidelines/styles/icons/IconRecommendations.js#L185)