**Sections:**
- [[Processing Project]]
- [[Create a New Processing Project Record]]
- [[Edit Processing Project Fields]]
- [[Update Accession Status]]
- **Remove Processed URC Boxes**
- [[Create New Storage Records (Outputs)]]
- [[Relocate Original Records (Call-Out Forms)]]
- [[Create Clamshell Box Dividers]]
- [[Generate Processing Project Statistics]]
- [[Processing Project: Reports and Actions]]
- [[Processing Project: Database Structure]]

## Update URC Box information
When you process a [[URC Box]] during arrangement and description, you need to register that it has been physically **removed**.
- The AIS [[URC Box]] record is retained, but information about its status and location must be updated.
- This can be done directly from the **URC boxes (input)** tab on the [[Processing Project]] record.

## Remove boxes
The **URC boxes (input)** tab displays in table form all [[URC boxes|URC Box]] that are registered to the [[Accessions|Accession]] listed in the `Accessions` field on the **Identity** tab.
- Boxes that have been already processed ("removed") will be greyed-out.

To remove a [[URC Box]]:
- Click the red `X` in the `Remove` column.

Removal updates a number of fields in different database tables:
- An `End date` is added to the `Holding` record to retain the box's location history.
- The `Status` of the [[Location]] record is changed to "Available", freeing it up to receive new boxes.
- The `Processing project ID` is added to the [[URC Box]] record to link the box to the [[Processing Project]].
- Several status fields in the [[UR CBox]] record are updated: `Lifecycle` (="Removed"); `Workflow` (="Processed"); `Removed by` (=current user); and `Removed date` (=current date).

## Un-do removal
There is no `un-do` button: if you mistakenly remove a box and want to restore it, you need to manually update a number of different fields to restore the original data.

From the list of [[URC Boxes|URC Box]], click the `Box ID` of the box you want to restore. This will take you to the full [[URC Box]] record.

On the **Identity** tab of the [[URC Box]] record:
- Change `Workflow` to "Shelved".
- Change `Lifecycle` to "Backlog

On the **Workflow** tab of the [[URC Box]] record:
- Clear the `Processing Project ID` field.
- Clear the `Permanently removed date / by` fields.

On the **Location** tab of the [[URC Box]] record, click the `Edit` icon (pencil) of the location you want to restore.
- In the popover window, clear the `Date removed from location` and `Staff` fields.
- Click the `Close` button to close the popover.

Click the `Location` field in the list to navigate to the [[Location]] record.
- On the **Identity** tab of the [[Location]] record, update the `Status` field if required (e.g. change to "Full").

## Screenshot
![](https://github.com/SFU-Archives/ais-database/blob/main/images/processing-project-urc-boxes.png)

`Last updated: Dec 1, 2023`
