This page will describe the many tabs of the VISION input spreadsheet.

The VISION input spreadsheet is able to hold up to five stored simulation cases.  These cases can have independent values for most relevant parameters, however certain ones should keep similar formats. This includes the length of each simulation, and the number of years of input data for each case.  Additionally, fuel recipes and separations splits matrices are shared between simulations cases, so they need not be duplicated.

Inputs for VISION are generally in the form of either successive scalar variables (one variable per row), or columnar vectors of annually specified data. Scalar values generally have three descriptive columns to start (category, parameter name, and parameter range/units) followed by five columns of values corresponding to each of the five stored cases.  Annual data will have a first column showing the simulation year followed by five columns, one for each stored case.  Multiple tables of vector data may be arrayed horizontally across the workbook.  Each table will have the parameter name and units listed at the top, and a case name at the header of each column.  Additional guidance may be given through notes or labels overlaid on the page.

# Step1
`Step1`, naturally, is the starting point for most user interactions with the input deck.  On this page are defined two key scenario parameters (the name and the description).  Additionally, buttons are provided to execute embedded macros for both saving selected scenarios to an input library, for loading them from a library of saved cases, and for navigating quickly to the various other sheets in the input file.  Note that these macros were developed for an earlier version of VISION, and they do not copy over all of the relevant information from one scenario to another.  There are several inputs (most notably the Fuel Recipes, Recycle Strategy Matrix and Separations Stream Splits sheets) which do not have base case-specific entries but instead are shared across all base cases).  Using these macros further requires updating any contained pointers to ensure consistency with references to the previously mentioned shared sheets.

#PickLists
This sheet is typically hidden, and has no user-facing elements.  It collects various values that are spread across the workbook into lists so that PowerSim is able to read them to populate dynamic ranges.

# System Inputs
These sheets provide general simulation parameters.

## General Setup
### Start Simulation Year
This may be an absolute (i.e. 2021) or relative (i.e. 0) year, but must be an integer.
### End Simulation Year
This should be an integer value that is based on the same timescale as the start simulation year.  Note that the span of the simulation does not need to match the span of the annual input values.  If the simulation length exceeds the input values, then the final input values are repeated.
### Initialization Time
Because of the time required for new facilities to transit the construction pipeline, initial mass flows are pre-populated assuming steady-state operations.  This value is the minimum number of years before new facilities can come online.  When using pre-determined build schedules, this value may be set to zero.
### Used Fuel Decay Switch
This value determines where isotopic decay calculations are enabled, either in wet storage, dry storage, or separated materials storage.  See the attached note for details.
### Automated Retirement
This parameter has been deprecated.

## Uranium Resources
### Uranium Resource To Use
Select which value from the three below to use for total uranium availability.  
### Known U Resources, Estimated Conventional U Resources, Estimated Unconventional U Resources
These values are mirrored from the [NEA Redbook](https://www.oecd-nea.org/jcms/pl_28569/uranium-resources-production-and-demand-red-book) estimates for uranium availability.  Note that user specified values may also be used if desired.
### Natural Enrichment
The U-235 enrichment of natural ore.
### Initial Depleted Uranium Stock
The mass of depleted uranium tails to include at the start of the simulation.
### Tail Enrichment
The specified U-235 enrichment of tailings from the uranium enrichment process.
### Use Depleted Uranium before Recovered Uranium
A TRUE/FALSE option to prioritize use of DU over RU for fuel fabrication.

## Ordering Options
### Reactor Order Setting
This determines the logic used by the model to order new reactors.  See [here](wiki/02-The-VISION-Model#reactors) for details.
### Build Backup Reactors
If true, the model utilizes a used-fuel forecasting algorithm to estimate whether sufficient material will be available to support continuous operation of a requested recycling reactor.  If there is not enough fuel, then an alternative non-recycling reactor will be built instead.  If the option is false and a fuel shortage occurs, then power output will diminish accordingly.
### Fuel Fab Order Setting, Separations Order Setting
If set to zero, VISION will not model the construction, operations, and retirement pipeline for the associated facility, and will instead provide the necessary throughput as a service.  If set to 1, it will model this pipeline using parameters in the corresponding facility definition pages.

## Miscellaneous
### Yearly Input Starting Year
### Yearly Input Ending Year
These values set the starting and ending values for the dynamic enumeration range used by PowerSim to hold the annually varying input values.  The starting value should not be changed.  The ending value may be changed to any number less than 300 (using the provided 300 year input templates).  This will cause values beyond the end year in the input deck to not be read.  If a value greater than 300 is needed, then all corresponding arrays in the input deck must be updated as well.  Extensions beyond 300 years may also cause issues in the output deck where stacked arrays begin to overlap, causing data loss.

# Energy Demand
This sheet specifies a single variable, the Annual Demand for Nuclear Energy, that the simulation attempts to meet through construction and operation of the nuclear fleet.  Data is given annually for the number of years of input that are specified in the `Yearly input ending year` variable in the General Setup Miscellaneous section described above. 

# Reactor {1..N}
These pages contain the basic reactor parameters.  Your input deck may have up to 10 Reactor tabs, but generally three or four.  These correspond to the Fuel Fab N tabs that are described later (e.g. Fuel Fab 1 creates fuel for Reactor 1).

## Reactor Settings
### Licensing Time
The number of years allocated to the licensing step of reactor construction.  This informs when a construction decision must be made in order to have a reactor start on time to meet changing electric demand.

### Construction Time
The number of years that are required for the plant to be built.  This informs when the construction must begin to meet changing demand.

### Lifetime
The number of years that the plant will operate before retirement.

### Reactor Power
The electric power of the reactor in megawatts

### Thermal Efficiency
The fraction of thermal power converted to electrical power.  VISION builds reactors to meet electric power demand, so this value converts to thermal power, which helps determine fuel mass flow rates.

### Final GWE for % Growth
This deployment strategy has not been utilized in some time, so its functionality is questionable.

### Spent Fuel to Permanent Disposal
If this is set to true, then fuel from dry storage is sent to the permanent repository buffer as capacity and flow limitations permit.

### Spent Fuel to Managed Retrievable Storage
If set to true, then fuel from dry storage is sent to the monitored retrievable storage buffer as capacity and flow limitations permit.  Fuel may then be moved to the permanent repository buffer as permitted until it becomes full.

### Initial used fuel in wet storage
The initial mass of used fuel to populate in the wet storage buffer.  Two values: mass in thousand metric tons, and fuel recipe number.

### Initial used fuel in dry storage 
The initial mass of used fuel to populate in the dry storage buffer.  Two values: mass in thousand metric tons, and fuel recipe number.
## Reactor Number by year/percentage by year/percent total
This input consists of a tall table with annual input values arranged by row and base case selection by column (5 columns).  The value in each cell specifies either the number, fraction-of-constructed, or fraction-of-fleet (depending on the value selected for `Reactor Order Setting` on the `System Inputs` sheet).

## Fuel Selection
This input is a set of five tables (one for each base case), each with six columns corresponding to recycling passes 0 through 5, and one row for each year of input specification (typically 200 or 300).  The entries in each cell correspond to the fuel ID numbers in the first row of the `Fuel Recipes` sheet (described below).

## Legacy Fleet Retirement Rate
This final table specifies for each input year the number of this type of reactor that will retire in that year.  These are termed `legacy` reactors, the total count of which is given by the sum of the column.

# Separation N
These sheets provide general settings for each type of separations facility utilized by the scenario.

## Separations Settings
### Separations Construction Time
The number of years to build a separations facility (should be a multiple of the timestep)

### Separations Lifetime
The number of years the separations facility operates before shutting down

### Separations Duration
The number of years between when fuel arrives at the separation facility and leaves as separated material.  This should be a multiple of the timestep.

### Unlimited Separations Capacity
When set to True, material is separated according to the rate at which it arrives at the facility, with no regard for facility sizing.

### Separations Facility Size
The annual throughput of a single separations facility.

### Initial Pu239 Stockpile
An initial mass of Pu239 that can be optionally specified as being present for recycling.  This value is useful for testing and for simulating scenarios where weapons grade material is down-blended and converted to reactor fuel.

### Separations Start Date
The earliest simulation year where the separations facility can begin to operate.

## Waste Disposition Settings
The Separations Matrices in the VISION model have 33 pre-defined output streams to which material may be routed.  At the end of the simulation, these may accounted under various general ledgers based on the input values given in these entries.  The key for these values is given in a note attached to the `Waste Disposition` column header.

## Separations Capacity
This input vector gives the total capacity of this separations type for each input year of the simulation.

## Separations Matrix
These 30 input vectors (grouped by the five base cases and the six fuel passes) specify the isotopic separation matrix to be utilized for this separations facility for each year of the scenario.  The value `i` corresponds to sheet `Separation Stream Splits i`.

## Facility Capacity Factor (Annual)
This input vector gives the facility capacity factor by year for the separations facility.  It should be a value between 0.0 and 1.0 inclusive.


# Fuel Fab N
These sheets provide parameters for the fuel fabrication facilities utilized by the scenario.

The fuel fabrication model takes raw and recycled materials and converts it into a form that can be used by the reactor model.  There is a 1:1 correspondence between the product of Fuel Fab `i` and reactor type `i`.
## Fuel Fabrication Parameters
These parameters set out the basic data needed for the fuel fabrication and enrichment modules.

### Fuel Fab Construction Time
The number of years required to build the fuel fabrication plant.  This should be a multiple of the timestep size (0.25 years)

### Fuel Fab Lifetime
The number of years that the facility operates.

### Fuel Fab License Time
The number of years for the licensing of the facility.  This should be a multiple of the timestep.

### Enrichment Time
If isotopically enriched fuel is used, this parameter gives the number of years required for enrichment to occur.  This should be a multiple of the timestep.

### Fuel Fabrication Time
The number of years required for the feed material to be converted to finished fuel.  This should be a multiple of the timestep.

### Wet Storage Time
The number of years in which the discharged fuel should be stored in a wet storage facility.  From there it may proceed to dry storage.

### Dry Storage Time
The number of years that discharged fuel should remain in dry storage.  From there it may proceed to recycling, repository, or retrievable storage.

### Unlimited Fuel Fab Capacity Switch
When set to true this bypasses the fuel fabrication lifecycle module and simply fabricates fuel to meet demand.

### Facility Size
The throughput of the fuel fabrication facility (in thousand metric tons per year?)

### Unprocessed used fuel cask mass loading
Spent fuel cask loading is given here as a ratio of the mass of the loaded cask per mass of the spent fuel heavy metal.

### Unprocessed used fuel cask density
Spent fuel cask density is given here in metric tons per cubic meter of volume(?)

## Annual Fabrication Capacity
If the `Fuel Fab Order Setting` value of 1 is given on the `System Inputs` sheet, then this table will specify the fuel fabrication capacity by input year in units of one-thousand-metric-tons per year.

## Annual Fabrication Capacity Factor
As with the above, this specifies the capacity factor for the facility per year of operation.

# Back-end Specifications
These sheets provide parameters for certain back-of-the-fuel-cycle modeling capabilities.

## MRS Flow Capacity
This sheet contains a single input array that specifies the number of kilo-tons per year of fuel (heavy metal content) that can be transferred from dry storage to monitored retrievable storage.

## Repository Holding Capacity
This sheet contains a single input array that specifies the number of kilo-tons of fuel that the permanent repository can hold in a given year.

## Repository Flow Capacity
This sheet contains a single input array that specifies the number of kilo-tons of fuel per year that can be transferred into the permanent repository from dry and monitored retrievable storage.

# Fuel Recipes
The fuel recipes sheet contains all of the fuel data for all of the scenarios. This data is shared between the scenarios, and is not copied over by the import/export macros, so care must be taken to copy and paste the columns manually, ensuring that the `Fuel Recipe ID Number` values are unique.

Each column in this table defines a single fuel recipe, and as many columns as necessary (up to the size limits for dynamic arrays imposed by your version of Powersim) may be given.  The values of each row of the recipe are given below.
## Fuel Parameters
### Burn-up
This value gives the amount of thermal energy extracted from a given mass of initial heavy metal in the fuel.  This value ties the mass flows through the reactor to the (thermal) power level.

### Capacity Factor
This unitless factor is the annual-averaged fraction of time that the reactor is operating at full power.  (this accounts for periodic maintenance and refueling outages as well as potential load-following operations).

### Fuel Residence Time
Many reactors operate on multi-year fuel cycles and use multi-region core designs where a given batch of fuel is irradiated for multiple cycles in order to improve the fuel efficiency and utilization.  This fuel residence time (in years) captures this aspect.  It is used to calculate the total mass of fuel that must be resident in a reactor for initial startup, continued operations, and that will be discharged upon retirement.

### Fuel Flow Control
This value determines which subset of transuranic isotopes are considered fungible when used to create fresh fuel from recovered material buffers. 
For further explanation, see [here](/02-The-VISION-Model#managing-the-winery-problem) 

The values below are available for use:
1. Conserve Pu-239
2. Conserve Total TRU (Np-237-Cf-252)
3. Conserve Total Pu
4. Conserve All U except U-238
5. Conserve All Fissile isotopes (U-233, U-235, Pu-239, Pu-241, Am-242m, Cm-243, Cm-245, Cm-247, Cf-249, Cf-251)
6. Conserve Trans-thorium (Pa-231 through Cf-252, except U-233, U-238)
## Mass Fractions
The compositions of the active fuel material are given as mass fractions that are broken down in 81 separate isotopes of interest and functional groups.  These items include most of the uranium and minor actinide isotopes of interest along with a variety of fission and decay products. At the bottom of the input and output columns is a calculated total column.  This is not used by VISION, but is provided as a convenient quality check of the user.
 
It is assumed that fuel loading mass is equal to fuel discharge mass.

## Fuel Coflows
Coflows provide a mechanism to track materials of interest that are part of the nuclear fuel assembly that are not the fuel material itself, such as cladding or fuel matrix material.  These are optional values that are not required in order for the simulation to function.  

## Recycle Strategy Option

This sheet enables the user to select which of the recycling strategy matrices (defined on the following sheet) will be used for each year of the simulation to prioritize the selection of used nuclear fuel types to supply each of the operating separations facility types.  The numbers 1 through 15 correspond to the 15 matrices set out on the Recycle Strategy Matrix sheet that follows.

# Recycle Strategy Matrix
The Recycle Strategy Matrix defines the priority order in which used nuclear fuel from one reactor and pass is allocated to available capacity for given separations facilities.  This sheet has 15 individual matrices arrayed horizontally across the sheet.  Each matrix has columns labeled `S1` to `S10` and one labeled `Disposal`, corresponding to the ten potential separations facility types that the VISION model may accommodate (though in its default configuration this is limited to four types).  Each successive row contains a code value indicating the fuel type to next pursue to for input for the separations facility.  The codes are composed of a two-digit fuel type identifier concatenated with a single digit fuel pass identifier, as indicated in the descriptive tables at the top of the sheet.  

It is important to note that these matrices are utilized by all of the stored cases and are not included in the import/export macros used to copy data from one input file to another.  These must be manually transferred, taking care to not overwrite matrix values utilized by other saved cases.

# Separations Stream Splits {i}
Each sheet `Separation Stream Splits 1`, `Separation Stream Splits 2`, etc. is an identically formatted matrix that maps the mass flow as it goes through the separations facility.  Note that it is not necessary to use values in order (1,2,3...etc.)  They can be any unique integer value and be placed in any order; they just need to correspond appropriately to the separations matrix selections in the `Separations N` sheets.  (The value of i is, in effect, a pointer.) 
Each isotope, group, and coflow of the incoming fuel type (in rows) is partitioned by mass to the output streams (given in columns).  Certain outputs are pre-defined (such as `gaseous waste`, `recovered uranium- high`, and `fuel type 1`), while others are available for generic, user-defined purposes.  It is critical to ensure that each isotope sums to 1.0 across all output streams, as otherwise material will be artificially created or destroyed.
