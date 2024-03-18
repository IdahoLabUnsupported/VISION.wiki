Welcome to the VISION wiki!

This page is currently under initial development.

# Purpose and Methodology of VISION
The _V_er_I_fiable Fuel Cycle _SI_mulatio_N_ Model is a comprehensive simulation of the nuclear fuel cycle from mining through disposal using a system dynamics[citation link] framework.  VISION takes as input certain scenario parameters (duration, power demand growth, fuel recycling parameters, etc.) from which is computes a set of relevant outputs (long-term radiotoxicity in disposal, actinide recycling rates, etc.) that can be used to evaluate the fitness of the scenario according to the user's metrics.  The model itself does not specify any of the properties associated with any reactor type (e.g. LWR, SFR).  Instead, all parameters are loaded from an input spreadsheet, and so may be generalized or specified as desired by the user.  The input spreadsheet likewise contains parameters defining the fuel recipes for the reactors, the permitted separations processes, and the scenario deployment values.

Additionally, the scenario model incorporates advanced facility deployment logic to support simulations of various upset conditions and contingency plans.  These include the active forecasting of used fuel supplies to support recycling reactor startup (and adjustments to the rates of deployment to ensure fuel sufficiency) the backfilling of fuel shortages with new enriched product, or the temporary shutdown of active reactors when/if fuel supplies fall short.  Nuclear fuel is modeled as a vector of 88 isotopic mass fractions for both charge and discharge) with core size and refueling requirements computed based on the fuel's specified discharge burnup, core residency time, and reactor power level.  Partitioning of fuel in recycling processes is determined by user-defined matrices which permit modeling of arbitrary process, with allowances for specific waste and reuse streams.  New fuel can be fabricated from combinations of fresh and recycled feedstock with sources chosen based on availability and a user-specified priority order.

# Getting Started
## Software and System Requirements
The VISION model runs in the [Powersim Studio](https://powersim.com/powersim-studio/) modeling environment, and utilizes a set of [Microsoft Excel](https://www.microsoft.com/en-us/microsoft-365/excel) workbooks for managing input and output data.  Powersim Professional, Expert, or Premium are required to support the large number of variables within the VISION model.  Powersim itself requires the Microsoft Windows operating system with at least 2GB of RAM and 50MB of available disk space.  The VISION model itself requires on the order of 100-200 MB of file space, depending on how the use chooses to manage their files (i.e. if they keep parallel working copies or overwrite old data as they go).

## Running a Simple Pre-Configured Scenario
Due to the complexity of both the formatting and the data of the VISION input spreadsheet, it is recommended that users start from an existing spreadsheet and make changes rather than attempting to recreate the entire input deck from scratch.
### Input
Use of multiple runs, selection of cases 1-5 from the input, specifying input file paths
### Output
How to use the embedded charts and the basic output files.
#### VISION Embedded Graphics
The VISION model hosts a number of charts and graphs that give the user immediate feedback on the results of the latest simulation.
...

#### Output Data 1 Workbook
The `Output Data 1` workbook is designed to serve as a comprehensive archival record of a simulation.  It contains many sheets of data intended to allow the user to later access any data of interest without needed to reopen or re-run the model itself.

TO DO: describe layout of the workbook

#### Output Data 2 Workbook
The `Output Data 2` workbook provides an abbreviated, more accessible view of the simulation results.  It pulls its data through links to a targeted copy of the `Output Data 1` workbook, and it includes macros to enable the importation of individual simulation runs from up to five different versions of the `Output Data 1` workbook.

TO DO: describe layout of the workbook

#### FCO Template Workbook
The `FCO Template` Workbook is an optional third layer of output.  This template pulls data from `Output Data 2` to populate a standardized template used by the DOE Fuel Cycle Options (now Systems Analysis and Integration) Campaign as part of their code-to-code comparison efforts.

TO DO: describe layout of the workbook

## Customizing an Existing Scenario
### Input Files
More in depth discussion of how inputs are organized and how the sheets relate to each other
### Fuel Recipes
Describe how dynamic arrays and recipe pointers are used to define fuel recipes
### Output Files
Describe the hierarchy of output files used in the SA&I analyses (Output 1, Output 2, template)

# Advanced Topics
## Contingent Fuel Supplies and Response to Material Shortfalls
One issue that can occur in a fully closed fuel cycle is a lack of recycled fuel availability for continuous reactor operations.  This may occur in practice due to unplanned equipment or facility outages or ill-considered changes to operational plans.  In simulations, this more likely occurs through either intentional scenario design (i.e. testing of scenario resilience to disruption) or through unintentional shortfalls in material supply.  In the VISION simulation, these occurrences are handled in one or two ways, depending upon which input settings are in effect.

If a `Pass0` fuel specification is given for the reactor (which is constrained to be an enriched uranium fuel), then that fuel is utilized whenever sufficient recycled material is not available, thus allowing the reactor to continue operating.  If, however, the reactor does not have a `Pass0` fuel specified then a fraction of the reactor fleet proportional to the shortfall is idled.  Fuel in this idled fraction is not advanced through the timestep bins.  Should a reactor be retired while in an idled state, a batch of fuel will be discharged from the reactor model for each timestep of the specified irradiation time according to a user-defined priority order that determines whether higher pass or lower pass fuel is associated with the retiring facility.

## Separate Modeling of Driver and Blanket
Discuss how construction times are linked, and how tracer isotopes are used to ensure fuel evolution is linked.

## Decay Calculations
Describe how the decay matrix is formulated and applied.

## Bypassing the Winery Problem
Describe the chosen approach to estimating the amount of fuel that can be produced from a given recovered material stock given the mismatch in recipe isotopics by matching the overall mass of a selected range of isotopes.  
 
## Forecasting Material Supplies to Determine Build Rates
Explain how we create a reduced-order model of fissile material availability to estimate the number of recycling reactors that can be supported by the evolving recovered material stockpile.  Be sure to cover limitations based on breeding vs burning and based on fissile material mapping options.



