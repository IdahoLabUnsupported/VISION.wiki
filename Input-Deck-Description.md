This page will describe the many tabs of the VISION input spreadsheet.

The VISION input spreadsheet is able to hold up to five stored simulation cases.  These cases can have independent values for most relevant parameters, however certain ones should keep similar formats. This includes the length of each simulation, and the number of years of input data for each case.  Additionally, fuel recipes and separations splits matrices are shared between simulations cases, so they need not be duplicated.

Inputs for VISION are generally in the form of either successive scalar variables (one variable per row), or columnar vectors of annually specified data. Scalar values generally have three descriptive columns to start (category, parameter name, and parameter range/units) followed by five columns of values corresponding to each of the five stored cases.  Annual data will have a first column showing the simulation year followed by five columns, one for each stored case.  Multiple tables of vector data may be arrayed horizontally across the workbook.  Each table will have the parameter name and units listed at the top, and a case name at the header of each column.  Additional guidance may be given through notes or labels overlaid on the page.

# System Inputs
## General Setup
## Uranium Resources
## Ordering Options
## Miscellaneous

# Energy Demand
This sheet specifies a single variable, the Annual Demand for Nuclear Energy, that the simulation attempts to meet through construction and operation of the nuclear fleet.  Data is given annually for however many years of input are specified in the `Yearly input ending year` variable in the General Setup Miscellaneous section described above. (TODO: put link here)

# Reactor 1..4
## Reactor Settings

## Reactor Number by year/percentage by year/percent total

## Fuel Selection

## Legacy Fleet Retirement Rate

# Separation 1..4
## Separations Settings

## Waste Disposition Settings

## Separations Capacity

## Separations Matrix

## Facility Capacity Factor (Annual)

# Fuel Fab 1..4
## Fuel Fabrication Parameters

## Annual Fabrication Capacity

## Annual Fabrication Capacity Factor

# Back-end Specifications

## MRS Flow Capacity

## Repository Holding Capacity

## Repository Flow Capacity

# Fuel Recipes
The fuel recipes sheet contains all of the fuel data for all of the scenarios. This data is shared between the scenarios, and is not copied over by the import/export macros, so care must be taken to copy and paste the columns manually, ensuring that the `Fuel Recipe ID Number` values are unique.

Each column in this table defines a single fuel recipe, and as many columns as necessary (up to the size limits for dynamic arrays imposed by your version of Powersim) may be given.  The values of each row of the recipe are given below.
## Fuel Parameters

## Mass Fractions
The compositions of the active fuel material are given as mass fractions that are broken down in 81 separate isotopes of interest and functional groups.  These items include most of the uranium and minor actinide isotopes of interest along with a variety of fission and decay products. At the bottom of the input and output columns is a calculated total column.  This is not used by VISION, but is provided as a convenient quality check of the user.
 
It is assumed that fuel loading mass is equal to fuel discharge mass.

## Fuel Coflows
Coflows provide a mechanism to track materials of interest that are part of the nuclear fuel assembly that are not the fuel material itself, such as cladding or fuel matrix material.  These are optional values that are not required in order for the simulation to function.  

## Recycle Strategy Option

This sheet enables the user to select which of the recycling strategy matrices (defined on the following sheet) will be used for each year of the simulation to prioritize the selection of used nuclear fuel types to supply each of the operating separations facility types.  The numbers 1 through 15 correspond to the 15 matrices set out on the sheet that follows.

# Recycle Strategy Matrix
The Recycle Strategy Matrix defines the priority order in which used nuclear fuel from one reactor and pass is allocated to available capacity for given separations facilities.  This sheet has 15 individual matrices arrayed horizontally across the sheet.  Each matrix has columns labeled `S1` to `S10` and one labeled `Disposal`, corresponding to the ten potential separations facility types that the VISION model may accommodate (though in its default configuration this is limited to four types).  Each successive row contains a code value indicating the fuel type to next pursue to for input for the separations facility.  The codes are composed of a two-digit fuel type identifier concatenated with a single digit fuel pass identifier, as indicated in the descriptive tables at the top of the sheet.  

It is important to note that these matrices are utilized by all of the stored cases and are not included in the import/export macros used to copy data from one input file to another.  These must be manually transferred, taking care to not overwrite matrix values utilized by other saved cases.

# Separations Stream Splits 1..N
Each sheet `Separation Stream Splits 1`, `Separation Stream Splits 2`, etc. is an identically formatted matrix that maps the mass flow as it goes through the separations facility.  Each isotope, group, and coflow of the incoming fuel type (in rows) is partitioned by mass to the output streams (given in columns).  Certain outputs are pre-defined (such as `gaseous waste`, `recovered uranium- high`, and `fuel type 1`), while others are available for generic, user-defined purposes.  It is critical to ensure that each isotope sums to 1.0 across all output streams, as otherwise material will be artificially created or destroyed.
