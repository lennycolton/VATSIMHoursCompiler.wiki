## Select Columns
Select the positions to be included in the results table (CID and Name are always included). When the application is first loaded, the column selection box will show all “root positions” (those with no parent).

N.B. Selecting a position will cause it, but not its child positions, to be displayed. To display a position and its children, you should select all of them, individually. However, the parent positions will always include the hours of their children.

### Buttons
* Parent: Return to the parent position of the current position.
* Children: View the child positions of the currently highlighted position.

## Results
The accrued time (in hours and minutes) by members on each of the selected positions.

### Buttons
* Re-Filter: Change the displayed positions, but do not connect the API to download more data.
  * This option only changes which columns are displayed. Changes to the details and conditions of positions will not be processed.
  * Any members which have been added since the last time data was fetched will appear blank.
* Get Data: Download data for the current members from the API and recalculate the accrued time on all positions, in line with any updates made on the Setup Page.
