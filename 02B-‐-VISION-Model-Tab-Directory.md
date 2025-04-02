# Shared Diagrams

The shared model diagrams within the VISION model contain graphical representations of the components of the model, their properties, and the linkages between them.  The user-interface within PowerSim is oriented around a visual and interactive approach to developing and maintaining models.  Each icon represents a variable (either a constant, a stock, or a flow), and the lines illustrate the connections where values from one variable are used in the calculation of another.  Double clicking on an icon will open a detail window which will show the specific calculations that are used.  This method is very helpful and appropriate for rapid development of simple models, but is perhaps not well suited for managing models of this complexity.  

## Startup - Disclaimer
This is the default landing page when the model is first opened.  Click through the legalese to get to the rest of the model.

## Diagram Directory
This diagram has links to the other diagrams within the model to facilitate navigation when in the 'Player' view, which simplifies the presentation of the model features for users who are not interested in developing the model.  Likewise, the other diagrams have links back to this page.

## Interface
This diagram has controls for selecting which base case is to be run and indicator 'gauges' to show the progress of the current simulation.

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