# Housekeeping 
Best practices to keep the model organized and avoid errors.  Color-coding, naming conventions, internal documentation, variable types, etc.
## Parameterized input
Explain the enumeration types and how they can be leveraged (reactor 1, 2, 3, fuel 1, 2, 3, separations, custom fields)

# Changing the timestep

# Changing the number of reactor and fuel types.
Although in principle, the number of fuel types can be different from the number of reactor types, in practice this scenario has never been tested and would probably result in a large number of unexpected errors.  However, by changing both the range definitions [insert range names here], the input file layout, and the output file layout, it is possible to increase or decrease the number of active reactor and fuel types.  I think the upper limit is 10, but this may also be malleable.  Keep in mind that adding more fuel or reactor types will negatively impact the computation time of the model.

# Creating new output values
A legacy of earlier versions of the VISION model is that a large fraction of the output data is printed in tabular form with multiple tables arrayed across each tab in the output spreadsheet.  This arrangement makes difficult the task of changing the dimensions of any of the output arrays by either changing the number of timesteps in the simulation (for row-stacked tables) or the number of elements in an array (for column-stacked tables).  
Should additional variables need to be exported from the model to the output spreadsheet, the recommended practice is to create either a new workbook linkage or a new page within an existing workbook so that legacy values are left in place.  (Instructions to follow)

# Creating new input parameters