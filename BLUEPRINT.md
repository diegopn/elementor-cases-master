# Technical Blueprint

## Purpose and scope
This WordPress extension adds a configurable Cases carousel widget for pages built with Elementor.

## Runtime structure
- elementor-cases.php loads the plugin and defines its entry point.
- class-elementor-cases.php checks runtime requirements and initializes plugin behavior.
- class-widgets.php registers the widget with the page builder.
- widgets/class-cases.php defines widget controls and rendered markup.
- assets/cases.css and assets/cases.js provide carousel presentation and interactions.
- assets/fonts/ and assets/img/ contain visual resources.

## Data and interface boundary
Widget controls provide repeated case entries and display settings. The rendering layer maps those values to markup; styles and scripts handle the responsive carousel and playback behavior.

## Maintenance
Keep requirement checks in the bootstrap layer, widget registration in the registry, and presentation behavior in the asset files. Preserve compatibility with the documented minimum versions.
