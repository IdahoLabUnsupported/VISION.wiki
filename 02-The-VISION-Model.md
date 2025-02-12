The VISION model itself exists on 33 separate diagrams in PowerSim (similar to sheets in an Excel Workbook).  Each diagram contains an assortment of icons and arrows representing individual variables and their interconnections.  The shapes and features of these icons give indications as to certain features or attributes, and a coloring scheme is applied to provide further visual indication of the variable's usage within the model.

This page will first describe the coding conventions used in the diagrams, and will then give a brief summary of each of the diagrams used in the model.  Finally, a brief description will be given of the other windows available within PowerSim and how they relate to the VISION model.

# VISION Fundamentals
This section describes how the basic components of the VISION model are arranged at a high level.

## The Fuel Cycle
pending 

## Facility Lifecycles
### Reactors
Specified legacy retirement, defined growth curves vs defined reactor build schedule.
### Other Facilities

## Isotopics and Fuel Composition
### Tracked Isotopes and Categories
See subpage
### recipes
### Managing the Winery Problem
fungibility of Pu/TRU closes the recycling calculations

### decay calculations

## Recycling and fabrication
### Buffers
### Separation matrices
### fuel supply priorities

## Forecasting Fuel Supply and Demand

# Running the Model
To run the model, it must first be opened in PowerSim.  This can be accomplished by either first opening PowerSim, going to File -> Open, and selected the VISION model file.  More simply, the user may double click the VISION model file.  When VISION opens, the Output Data 1 spreadsheet will open as well.

Once the model is open, the user should update the input spreadsheet selection if they are using a different input file than the default.  This is done by going to the Simulation menu and selecting Simulation Settings.  Go to the Placeholder Values tab and update the INPUT_DECK placeholder value to the desired file.

Assuming the input deck is up to date with what the user wishes to run, the model should then be reset using the Reset Simulation button on the top left of the PowerSim interface.  This will reload any external variables to get them to the latest state.  It will also reset the RUNINDEX counter to 1.  
Next, look on the Interface diagram within VISION to confirm that the 'Recycle Strategy Row Count' value is not '?', as this indicates a rare bug has arisen.  [ADD BUG FIX INSTRUCTIONS].  Then open the 'Select Base Case' drop down list and select the base case from the input deck that you wish to use.  Finally, confirm that the start and stop times from the input deck match those in the simulation by looking at the Simulation Time Horizon Table on the Interface diagram.  If they are different, press the Set Start Time or Set End Time buttons; this will update the built-in placeholder values and array bounds so that the simulation is ready to run.

To run the simulation, press the Play button at the top left of the PowerSim interface.  The simulation will run to completion, pausing for a while at the end as the data is exported to the output spreadsheet.

Once the simulation is complete, the user may either change the inputs, save the changes, reset the model, and run it again, or may advance the model.  Advancing the model using the Advance button on the top left of the PowerSim input will increment the RUNINDEX value and reset the simulation time to the start time.  A new base case may now be selected and run to completion.

When all of the planned simulations are run (up to 5), the model can be reset to start again.

When all work is completed, be sure to save the Output Data 1 spreadsheet prior to closing PowerSim.  If the results are to be archived or saved for later analysis, it is recommended to copy the output spreadsheet in a different folder for later use.

# Coding Conventions
Each variable in a diagram presents a detailed view when double-clicked.  The two most valuable tabs in the detail view are the definition and the documentation.
The definition tab shows the key properties of the variable being calculated, including units, dimension, and type (real, integer, complex, logical).  Code comments may be provided within the definition window by means of double forward slash marks `//`.  Liberal use of comments and indentation generally makes for more readable code.

The documentation tab contains two fields for providing written explanations of the calculations, and their use is highly encouraged.

## Colors, Symbols, and Organization
The variables within a diagram are represented by various icons with differing shapes and ornamentations denoting such features as scalar vs non-scalar values, whether they are 'ghost' variables copied over from other areas or diagrams, and whether they are computed at each timestep or at startup only.  For understanding these conventions, please consult the Constructor Diagram Symbols entry within the Powersim help menu.

Because the VISION model is quite complicated, a number of organizational conventions are utilized to make navigation easier. On the left side of most diagrams is an interface block, where all of the externally-defined variables are placed and colored red.  Their values are copied over to corresponding 'catching' variables that are used within the diagram.  These catching variables have the same name appended with the one or two letter code of the diagram name; this supports navigation when using the precedent and dependent windows.  Variables that are used as inputs in other diagrams are colored blue for easy identification.  Particularly complicated diagrams may be broken down into component calculations, each identified by a labeled `frame` (colored background box).  Constant-valued variables are identified using a bright green color.


## Units
One of the more useful features of PowerSim is that the calculations incorporate all necessary unit conversions.  Additionally, custom units can be defined for special cases; these can be seen in Global Units under the View menu.

Of particular note is how the model handles time.  The default timestep for the VISION model is one quarter of a year.  The internal calendar selected for VISION simplifies the year to consist of four quarters, each of which is 90 days, so each year will have 360 days.  Depending on how input assumptions are formulated and how subsequent calculations are performed, this may result in discrepancies when comparing results against those of other models.

## Ranges
PowerSim enables users to create multidimensional arrays where the extent and enumeration of each dimension is given by a Range.  Ranges in PowerSim are defined in the Ranges view list which is accessed under the view menu.  A range is an enumerable (countable) collection of items defined through either lower and upper bounds, sets of text entries, or subsets of other ranges.  Ranges may be static (given fixed definitions within PowerSim) or dynamic (loaded at startup from Excel inputs); both types are utilized in VISION.

Notable ranges used in the VISION scenario include the following: 
 - `Master Mat List`, which contains the comprehensive listing of all materials tracked within the VISION model.  Numerous subranges are defined from this list.
 - `Pass` is an enumeration of the number of times that a fuel quantity has been recycled through a reactor.  After `Pass5`, the fuel is assumed to have reached equilibrium, and further recycling results in more `Pass5` material.
 - `SIMULATION TIME` is a dynamic numeric range that reads the start starting and ending year from the input spreadsheet.
 - `Consolidated Recipe Entries` is a dynamic enumeration range that loads the indices used to correlate selected fuel recipes.

In general, it is highly encouraged when modifying the VISION code to utilize ranges and enumerations where possible, as hard-coded numerical ranges often lack context.

# Shared Diagrams
## Startup - Disclaimer
This is the default landing page when the model is first opened.  Click through the legalese to get to the rest of the model.

## Diagram Directory
This diagram has links to the other diagrams within the model.  Likewise, the other diagrams have links back to this page.

## Interface
This diagram has controls for selecting which base case is to be run.

## Initialize
This diagram contains the interfaces to the input spreadsheets and performs the down-selection to the chosen base case values.

## Output Graphs
This diagram contains an assortment of graphs showing the state of the simulation.

## (A) Uranium ore inventory
This diagram tracks the consumption of uranium on both an ore and a heavy-metal basis.

## (C) Enrichment Capacity
This diagram computes and tracks the amount of separative work required for uranium enrichment.

## (D) Fuel Fabrication Facilities
This diagram models the lifecycle of fuel fabrications facilities if that option is enabled.

## (ED) Energy Demand Prediction
This diagram predicts both the future energy demand to be met by each reactor type and the available recycled material inventory to support such reactors as will require it.  If shortages in material are forecast, then alternative build schedules may be deployed.

## (Ff) Separation Fuel Makeup
This diagram computes the mass of recycled fuel that can be created from available separated material stocks including logic for various recovered-uranium enrichment and blending approaches and implementing the chosen approach to solving the so-called Winery Problem (described HERE).

## (FC) Fuel Cycle
This diagram tracks the movement of fuel through the fuel cycle, from fabrication, through the reactor, to storage and disposal.  It does not compute the recycling of fuel.

## (R) Reactor Life Cycle
This diagram tracks the lifecycle of the reactor fleet, from ordering through retirement.

## (Rf1) Reactors Load Calc
This diagram computes the mass of fuel required to support the operational reactor fleet in the subsequent timestep.

## (Rf2) Fuel pre-ordering
This diagram computes the mass of fuel required to support new reactor construction.

## (F) Separations Facilities
This diagram models the lifecycle of separations facilities, should that option be enabled.

## (G) Mass Calculations
This diagram extracts metrics of interest from across the other diagrams and prepares them for export to the output workbook.

## (Fcp) Separations Capacity
This diagram computes the movement of fuel to separations.

## (I) MRS Lifecycle
This diagram models the lifecycle of Monitored Retrievable (waste) Storage facilities.

## (Ic) MRS Capacity
This diagram computes the required MRS capacity to be built.

## (L) Repository Lifecycle
This diagram models the lifecycle of the high level waste repository facilities.

## (Lc) Repository Capacity
This diagram computes the capacity required of the repository facilities.

## (Lf1) Repository Flow Rates
This diagram computes the rate at which material is transferred to the repository.

## (Lf2) Repository
This diagram computes the mass stored in the repository.

## (Rr) Fuel Recipes
This diagram loads the fuel recipes from the input spreadsheet and populates them into the appropriate variables.

## (Rf) Fuel Consumption
This diagram computes the rate at which fuel is consumed at various times in the future.

## Output Value Diagrams
These diagrams all extract and convert mass values from select areas of the fuel cycle and export them to the output spreadsheet having applied various conversion factors.
 - (PR) Weapons Usable (a rudimentary proliferation attractiveness metric)
 - (WM1) Waste Mass (mass of waste streams)
 - (WM2) Toxicity (toxicity of waste streams)
 - (WM3) LTHeat (long-term heat production over repository timescales)
 - (WM4) LTDose (long-term radiation dose rates over repository timescales)
 - (WM5) Heat Rate (short-term heat production rate)
 - (WM6) AN-N-G Dose (Alpha, neutron, and gamma dose rates over short terms)
 - (WM7) Gamma Neutron Emission (gamma and neutron emission rates)

# Other Information
Other areas of the VISION model, notably the connections between the model and the input and output spreadsheets, can be found by opening the Project Explorer within the View menu.  The VISION model itself is located in the VISION Flow Model entry, while the input, output, and static data sets are located in the other folders as labeled.  Manipulation of the input and output connections is considered an advanced technique, and will be discussed elsewhere.