# Purpose and Methodology of VISION
The **V**er**I**fiable Fuel Cycle **SI**mulati**ON** Model is a comprehensive simulation of the nuclear fuel cycle from mining through disposal using a [System Dynamics](https://en.wikipedia.org/wiki/System_dynamics) framework.  VISION takes as input certain scenario parameters (duration, growth rate of power demand, fuel recycling pathways, etc.) from which is computes a set of outputs (long-term radiotoxicity in disposal, actinide recycling rates, etc.) that can be used to evaluate the fitness of the scenario according to the user's metrics.  The model itself does not specify any of the properties associated with a given reactor type (e.g. LWR, SFR).  Instead, all parameters are provided as input from a spreadsheet, and so may be generalized or specified as desired by the user.  

The scenario model incorporates advanced facility deployment logic to support simulations of various upset conditions and contingency plans.  These include:
* Active forecasting of used fuel supplies to support startup of new reactors using recovered materials
* Adjustments to the rates of deployment to ensure adequate supplies of recycled material to support continuous operations
* Backfilling of fuel shortages with new enriched product or other contingent fuel sources
* Temporary shutdown of active reactors when/if fuel supplies fall short.  

Nuclear fuel is modeled as a vector of mass fractions for 88 selected isotopes and groups for both charge and discharge from the reactor. Core mass and refueling requirements are computed based on specified discharge burnup, core residency time, and reactor power.  Partitioning of fuel through recycling processes is determined by user-defined matrices which permit modeling of arbitrary processes with allowances for specific waste and reuse streams.  New fuel can be fabricated from combinations of fresh and recycled feedstock with sources chosen based on availability and a user-specified priority order.

## The Basics of Fuel Cycle Scenarios
At first glance, fuel cycle scenario modeling would appear to be a simple matter of tracing material from one point to another, the meshing of causal loops feeding back against each other, combined with variable nuclear decay rates, and time-of-use constraints can result in a rich variety of behaviors that are not always apparent from the initial conditions.  Models of nuclear fuel cycle scenarios focus on predicting material flows to provide insights into the viability of proposed alternatives.  These include assessing the sufficiency of available resources, the efficacy of proposed waste reduction techniques, or the net attractiveness of material stocks for malign diversion.  

Most fuel cycle scenarios are centered on the deployment and operation of nuclear reactors, where the thermal energy or a derivative thereof (hydrogen, electricity, etc.) is the primary product produced.  In VISION, reactors are ordered, built, operated, and retired based upon either a prescribed schedule set out directly by number or computed in order to meet a given energy demand curve.  Functionality embedded in the model is able to forecast the net amount of fuel that is provided to or extracted from a given reactor utilizing recycled fuel.  This forecast can then predict when the construction of a proposed reactor will result in a shortfall in available fuel, thereby causing the reactor to fail to operate.  In these situations, alternative, non-recycling reactors can be built instead, thereby increasing the inventory of used fuel to support subsequent recycling reactors at a later date.

Fuel discharged from a reactor is initially held up for a fixed period of time corresponding to typical wet pool storage.  After a fixed period, the fuel may then be moved to another buffer representing dry cask storage.  Once in dry storage, fuel may either remain in place, be moved to a retrievable storage buffer, be moved to permanent disposal, or be sent to a recycling facility where the constituent elements can be separated for recombination into new fuel or alternative waste products.

Material recovered from separations processes is discharged after a user-defined fixed processing time into so-called separated material buffers.  It is from these buffers that the constituent materials for recycled fuel are drawn.  One problem faced by fuel scenario models is that the precise isotopic composition of material extracted from used fuel rarely, if ever, matches with the isotopic composition specified for the recycled fuel.  This problem is further complicated by the ongoing radioactive decay of the separated materials and the complicated time-phasing of the arrival and usage of the fuel material at the separations plant.  This is often referred to as the Winery problem (i.e. the incoming material has a range of vintages and flavors which affect their mixing and usability for certain applications).  Simplifying assumptions are often applied at this point so that a tractable (if approximate) result can be obtained.  In the VISION model, it is assumed that all isotopes within a control set may be treated interchangeably.  These so-called control isotopes are defined in the input deck as being either plutonium 239, Pu 239 + 241, All Pu, or all transuranics (DOUBLE CHECK THIS). Thus, a spent fuel stream containing 3-kgs of Pu-239 and 1-kg of Pu-241 could be utilized to create 3-kgs of 30-kgs of fuel requiring 10% Pu-239 under the Pu-239 control group, or 40-kgs under the Pu-239+241 control group.  In the latter case, the model will convert the 10-kg mass of Pu-241 into Pu-239.  Though this of course violates physics, it keeps maintains the tractability of the calculations.  In either situation, an accounting is kept of the net masses of materials that are spontaneously created or destroyed through this process.

# Getting Started
## Software and System Requirements
The VISION model runs in the [Powersim Studio](https://powersim.com/powersim-studio/) modeling environment, and utilizes a set of [Microsoft Excel](https://www.microsoft.com/en-us/microsoft-365/excel) workbooks for managing input and output data.  Powersim is available in several editions with varying features and limitations.  Powersim Professional, Expert, or Premium are required to support the large number of variables within the VISION model.  Powersim itself requires the Microsoft Windows operating system with at least 2GB of RAM and 50MB of available disk space.  The VISION model itself requires on the order of 100-200 MB of file space, depending on how the user chooses to manage their files (i.e. if they keep parallel working copies or overwrite old data as they go).  As is often the case, computational performance improves with greater memory availability.

Once Powersim has been installed, it is recommended that new users work through some of the included tutorials in order to familiarized themselves with the general features, user interface, and operations of the software.  

## Downloading VISION
The VISION model (as updated) consists of at least three files: the input workbook, the model file itself, and the output workbook.  These are available for download from this site.  Additional output data processing can be performed by linking additional spreadsheets to the primary output files. Once the user has obtained these files, they begin by opening Powersim, and using it to open the VISION.sip model file.  When Powersim does this, it will also open the corresponding input and output workbooks.

![image](https://media.github.inl.gov/user/61/files/435b376e-4d66-44c5-985b-0f8943a69901)

Once the model has opened, press the 'reset' button (circled above) to ensure that all variables are initialized to their proper starting values from the input spreadsheet.

Navigate through the click-thru agreement to the Interface tab to begin using the VISION model.

## Running a Pre-Configured Scenario
Due to the complexity of both the formatting and the data of the VISION input spreadsheet, it is recommended that users start from an existing spreadsheet and make changes rather than attempting to recreate the entire input deck from scratch.

The VISION model is configured around sets of five input scenarios (sometimes referred to as 'base cases').  Each input deck sheet has five parallel inputs which correspond to the base cases populated in the dropdown list on the main VISION interface. 

![image](https://media.github.inl.gov/user/61/files/2f8a8268-1919-4a39-9cb3-71aab3c895f2)


Once a scenario is selected, the user starts the computation process via the 'play' button on the Powersim menu.  It will advance through the simulation until the designated end time, at which point the results will be written to the first run of the output spreadsheet.  At this point, the user has three options.  If the results are as desired and they have no further calculations to do, they may close the model and use the saved results for further analysis. If the results are not as desired, they may make changes to the input workbook, save those changes, and then reset the model and try again.  Finally, if they have multiple consecutive simulations they wish to compare in a single output file, they may press the 'advance' button on the Powersim menu to move to the next RUNINDEX value and restart the model using a different base case.  At anytime, if the user presses the 'reset' button on the Powersim menu, the RUNINDEX value will be reset to 1 and any saved data may be overwritten.

### Input
The only input values shown explicitly in the VISION model are the base case names and descriptions along with the starting and ending dates of the simulation.  All user manipulations of the input parameters occur within the input spreadsheet.

### Output
A variety of embedded output graphs are provided within the VISION model so that users can track scenario progress and diagnose simple issues.  They may be found on the 'Output Graphs' tab, as shown below.
![image](https://media.github.inl.gov/user/61/files/7094ebd9-9a84-4d02-9fa3-31f51f9b5cb4)

For more detailed examination of the simulation results, the user should consult the 'Output Data 1' spreadsheet.  Within this spreadsheet, annual values for all of the key simulation variables are output to a number of individual sheets.  The variables are arranged according to both the RUNINDEX number (the final number in the sheet name) and the category of the variable (e.g. Toxicity, Waste Mass, etc.)  This workbook contains over 40 sheets per RUNINDEX value, and as such provides a comprehensive view into the simulation results.  More details can be found on the sidebar to the right.

The size and complexity of the 'Output Data 1' workbook renders it unwieldy for most routine analytical work.  For most uses, it is better to generate a separate linked workbook that will draw a relevant selection of values from the main 'Output Data 1' workbook.  'Output Data 2' is one such workbook.  It offers the important capability to store and retain values across multiple VISION runs, where the values within 'Output Data 1' are reset every time the VISION model is reset.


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



