Results from VISION scenarios can be viewed in two different ways.  Within a sheet in the PowerSim model are embedded an array of graphs which show various stocks and flows as the scenario runs.  These graphs are useful when developing scenarios.  
At the conclusion of a scenario, the VISION model outputs scenario results on an annual basis into a large Excel Workbook.  The values from multiple of these workbooks can then be aggregated down through two further linked workbooks in order to more easily compare the results of multiple runs.  There are certain caveats and peculiarities to be aware of when using these spreadsheets.  It is also possible to go into the VISION model and change which variables are exported and how they are aggregated; this is described in the section on customizing the VISION model [TO DO: add link].

# Embedded Graphics
Within the 'Output Graphs' tab of the VISION model, and scattered around the other tabs, the user may find a variety of embedded graphs and tables, such as those below.

![image](https://media.github.inl.gov/user/61/files/2b938bb2-f166-4196-9b3f-6cd7ed26b9a2)


![image](https://media.github.inl.gov/user/61/files/13d38773-b324-4c08-877e-f591315cd65a)

These graphs primarily serve diagnostic purposes to indicate that the model is performing according to user expectations.  For publication-quality graphics and reports, it is recommended to utilize external plotting utilities with the data exported via the output spreadsheet.

# Output Data 1
Two general notes regarding the formatting of the data within this workbook:
1. While these sheets can be created automatically by PowerSim if they do not exist (as in the case where the user specifies a new name for the workbook within the PowerSim settings), it does not automatically overwrite existing data.  Thus, if a new run is partially completed and then reset, during the reset process all values from the partial run will be populated, while prior data is left as is.  Care should thus be taken to ensure that old results are not inadvertently mixed in with new.
2. The variables are arranged on the individual worksheets in a super-matrix format, where tables are laid out left-to-right in columns with further rows placed below.  The locations used for each of these are manually determined within the input/output tabs of the VISION model.  Extreme care should be taken when contemplating any changes to these pointers, as PowerSim generally will not warn you when you inadvertently overwrite your own data.
3. All of the sheet names have appended an integer between 1 and 5.  This corresponds to the RUNINDEX value in the VISION model.  This feature allows the user to run up to five scenarios one after the other with all of the outputs saved to the same file.  This practice is generally not recommended, as the output file becomes unmanageably large.  Instead, it is preferred to run each scenario individually, saving copies of the output file at each step.  Selected results from these files can then be aggregated and compared using the `Output Data 2` workbook described below.

The sheet `START HERE` contains some macros to delete the data from selected runs, but these macros have not been tested recently, so they may not function as intended anymore.

At the top of each table of output values is given the name of the variable in the VISION model from which the data is drawn, followed by the units associated with that variable, and optionally the array index value (when arrays are being output).

# Output Data 2
The `Output Data 2` spreadsheet was initially developed to allow users to aggregate selected output variables from up to five `Output Data 1` files for easier comparison and linking to subsequent downstream analysis tools and spreadsheets.  This decouples the actual running of the model from the record-keeping aspects in order to simplify the management processes and avoid errors.  However, it must be noted that these files have several limitations, and have not been rigorously evaluated to ensure they have been kept up to date with the latest changes to the VISION model.  

This workbook is primarily updated via the macros linked to the `START HERE` sheet.  These allow the user to copy a given run (1-5) from the `Output Data 1` workbook to the corresponding run number in this workbook.  (This is the key limitation of this system currently, where most use cases in `Output Data 1` are stored in run 1, which can only be copied to run 1 in this workbook.)

While results stored in this workbook can be viewed directly, it is more common for them to be further aggregated in other workbooks by linking the values of interest in standardized formats to facilitate analyses or inter-code comparisons, as described in the section that follows.

# FCO Template Files
This workbook is a further abbreviated presentation format used for the inter-model comparison activities of the Fuel Cycle Options campaign.  Data is populated via links to an `Output Data 2` workbook.  The specific file that is linked may be changed using the 'Workbook Links' tool on the 'Data' menu in Excel.  This tool may also be used to break the links so that the data remains fixed for archival purposes; if any changes were made to the workbook structure, it is recommended to save a separate copy prior to breaking the links, as this operation cannot be undone.  (If no changes were made, the user can always download a fresh, linked copy).

The data linked and charts created in this workbook were selected as part of an inter-model comparison exercise for fuel cycle transition analysis within the Fuel Cycle Options Campaign of the Fuel Cycle Research and Development section of the United State Department of Energy Office of Nuclear Energy.