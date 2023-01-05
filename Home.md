This Mod for TIBCO Spotfire® can be used to display a single calculated value sized to fill the whole visualization area.

<img src="https://community.tibco.com/servlet/rtaImage?eid=ka64z00000009pE&feoid=00N4z000003259u&refid=0EM4z000003UmQy" alt="Display Value Mod for TIBCO Spotfire®" width="60%">

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/TIBCOSoftware/spotfire-mod-displayvalue/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/TIBCOSoftware/spotfire-mod-displayvalue/releases), locate and download the source code.
2. [Build the project](https://github.com/TIBCOSoftware/spotfire-mod-displayvalue) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

This visualization can be used to show a calculated value from any dataset.

# Setup

By default this visualization will show the number of rows in the dataset.

Selecting a column on the value axis will display a calculated value based on that column. E.g you could display the sum of numbers in a numerical column, or the unique count of values in a categorical column.

## Formatting

The displayed value will be formatted according to the formatting of the column using in the calculation.

## Styling

The displayed value will respond to changes in the canvas style. Font and color are determined by the visualization canvas styling settings.