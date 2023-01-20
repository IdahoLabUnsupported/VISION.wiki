Welcome to the VISION wiki!

This page is currently under initial development.

# Purpose and Methodology of VISION

# Getting Started
## Software and System Requirements
## Running a Simple Pre-Configured Scenario
Due to the complexity of both the formatting and the data of the VISION input spreadsheet, it is always recommended that users start from an existing spreadsheet and make changes rather than attempting to recreate the entire input deck from scratch.
### Input
Use of multiple runs, selection of cases 1-5 from the input, specifying input file paths
### Output
How to use the embedded charts and the basic output files.
## Customizing an Existing Scenario
### Input Files
More in depth discussion of how inputs are organized and how the sheets relate to each other
### Fuel Recipes
Describe how dynamic arrays and recipe pointers are used to define fuel recipes
### Output Files
Describe the hierarchy of output files used in the SA&I analyses (Output 1, Output 2, template)

# Advanced Topics
## Contingent Fuel Supplies

## Separate Modeling of Driver and Blanket
Discuss how construction times are linked, and how tracer isotopes are used to ensure fuel evolution is linked.

## Decay Calculations
Describe how the decay matrix is formulated and applied.

## Bypassing the Winery Problem
Describe the chosen approach to estimating the amount of fuel that can be produced from a given recovered material stock given the mismatch in recipe isotopics by matching the overall mass of a selected range of isotopes.  
 
## Forecasting Material Supplies to Determine Build Rates
Explain how we create a reduced-order model of fissile material availability to estimate the number of recycling reactors that can be supported by the evolving recovered material stockpile.  Be sure to cover limitations based on breeding vs burning and based on fissile material mapping options.

# Customizing the VISION Model
## Housekeeping 
Best practices to keep the model organized and avoid errors.  Color-coding, naming conventions, internal documentation, variable types, etc.
## Parameterized input
Explain the enumeration types and how they can be leveraged (reactor 1, 2, 3, fuel 1, 2, 3, separations, custom fields)
## Facility Construction

## Creating new output values
## Creating new input parameters

