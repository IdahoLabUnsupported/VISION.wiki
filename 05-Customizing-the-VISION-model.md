One of the key benefits of using the PowerSim simulation environment for the VISION model is the relative ease with which non-programmers are able to make changes to the model in order to test their own hypotheses or develop their own methods.  That said, the size and complexity of the VISION model pushes the limits of what PowerSim is capable of, and requires a level of sophistication that makes complex or far-reaching changes difficult.  This page presents a few tips for those intrepid enough to make changes under the hood.

# Let PowerSim handle unit conversions
PowerSim computations are units-aware, so it is best to leave any conversions to the software and avoid hard-coding values or units whenever possible.  

# Housekeeping 
Keep individual diagrams as neat and tidy as possible.  Don't be afraid to break complex calculations into simpler pieces by using 'ghost' variables (copies of the original, colored red). This will make calculations easier to verify and debug.  Follow the coding conventions described [here](/02-The-VISION-Model#coding-conventions).

## Parameterized input
Most of the variables within VISION are multidimensional arrays with elements assigned according to various abstracted enumerated ranges.  These ranges are defined within the simulation menu in PowerSim, and can take on one of several types.  Enumeration ranges have elements with descriptive names.  The ordering of the elements is meaningful, in that sub-ranges can be selected to form their own linked enumeration.  This is used heavily in the list of materials; sub-ranges include those for all elements of a given isotope (e.g. U, Pu, etc.), or other categorical groupings.  This enables summations of such groups to be readily extracted from arrays with greater details.
Another important type of range is the Dynamic Range.  These ranges have either starting and ending points that are determined at runtime by input values, or enumerations that have values specified by input values (such as from a specified row or column within Excel).  These values are used to specify the start and end years based on input values, and to read in the index values for the listing of fuel recipes and separations matrix values.


# Changing the timestep
The timestep utilized by the simulation is 1/4-year by default, though it can be changed by updating the TIMESTEP parameter in the PowerSim simulation settings.  Although every effort has been made to ensure that the VISION model is time-step agnostic, it has not been officially tested using any other timesteps, so caution is advised when changing this parameter.

# Changing the number of reactor and fuel types.
Although in principle, the number of fuel types can be different from the number of reactor types, in practice this scenario has never been tested and would probably result in a large number of unexpected errors.  However, by changing both the range definitions [insert range names here], the input file layout, and the output file layout, it is possible to increase or decrease the number of active reactor and fuel types.  The VISION model input variables are largely configured to support up to 10 reactor and fuel types, but this has not been tested beyond moving from three to four.  Keep in mind that adding more fuel or reactor types will negatively impact the computation time of the model.

# Creating new output values
A legacy of earlier versions of the VISION model is that a large fraction of the output data is printed in tabular form with multiple tables arrayed across each tab in the output spreadsheet.  This arrangement makes difficult the task of changing the dimensions of any of the output arrays by either changing the number of timesteps in the simulation (for row-stacked tables) or the number of elements in an array (for column-stacked tables).  
Should additional variables need to be exported from the model to the output spreadsheet, the recommended practice is to create either a new workbook linkage or a new page within an existing workbook so that legacy values are left in place.  (Instructions to follow)

# Creating new input parameters
If new input parameters are required, it is suggested to examine some of the existing input parameters specified in the 'Initialize' sheet of the model.  This will give the user a feel for how parameters are organized within the spreadsheet and how they are parsed and imported within the model.  