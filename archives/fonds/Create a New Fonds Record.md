**Sections**
- [[Overview|Fonds]]
- [[Create a New Fonds Record]]
- [[Edit Fonds Fields]]
- [[View Related Records (Fonds)]]
- [[Assess Fonds Backlog]]
- [[Register Finding Aid Revisions]]
- [[Flag Actions for Follow-up (Fonds)]]
- [[Fonds: Reports and Actions]]
- [[Fonds: Database Structure]]

## Create a new record
You can create a new Fonds from the Archives Module **Home** screen, from any Fonds **View** or **List** screen, or from other tables that provide a field for fonds identifiers (`refCode`). Any of these starting points will take you to a dedicated **Data Entry** screen.

From the Archives module **Home** screen:
- Click the **Fonds** tab.
- Click the `+ New fonds` button below the filter portal in the lower right corner of the screen.

From any Fonds **View** or **List** screen:
- Click the `+` icon in the NavBar in the top right corner of the screen.

From related records in other tables that use fonds identifiers:
- Click the `+` button next to the Fonds reference code field.

## Data entry screen
The **Data Entry** screen has two tabs: **Identity** and **Add index terms**.

### Identity tab
This tab gives the core set of required field for a Fonds record. See the field descriptions on the [[Edit Fonds Fields]] page for detailed guidance.
- [Reference code](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#reference-code)
- [Title](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#title)
- [Creator](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#creator)
- [Type of holding](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#type-of-holding)
- [Type of creator](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#type-of-creator)
- [Relation to SFU](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#relation-to-sfu)
- [Status](https://github.com/SFU-Archives/ais-database/wiki/Edit-Fonds-Fields#status)

**Notes:**
- A red arrow icon next to a field indicates a mandatory field not yet completed (arrow will disappear when a value is entered).
- The value in the `Reference code` field is auto-assigned to the next available number and cannot be directly edited here.
- `Creator` can be left blank at this stage if not known with certainty; for some collections this field may not apply.
- `Status` defaults to "Provisional"; it should be left at this value until an archivist has completed a full description in AtoM (then change to "Published").

## Add index terms
Add one or more Index terms to the Fonds.

Terms are drawn from a controlled [[Taxonomy]] (`Archival description index terms`) maintained in the Authority Control Module.

To add terms:
- Select the `Top term` from the drop-down list.
- Select the `Sub-term` from the drop-down list (list will only appear after you have selected a Top term).
- Click the `Add` button.

The term will now appear in the sidebar portal on the right side of the screen.

To delete terms:
- Click the `Delete` (trash can) icon next to its entry in the portal list and confirm request when prompted.

## Complete data entry
To complete data entry, click the `Finish` button in the top right corner of the screen.
- The **Data Entry** window will close and you will be routed to the new [[Fonds]] record on its standard **View** screen.

To quit the process without creating a new record, click the `Cancel` button.
- You will be prompted to confirm your request; click `OK`.
- The **Data Entry** window will close and you will be returned to your previous location in the system, no new record will be created.

## Screenshots
![](https://github.com/SFU-Archives/ais-database/blob/main/images/fonds/fonds-create.png)

![](https://github.com/SFU-Archives/ais-database/blob/main/images/fonds/fonds-data-entry.png)

`Last updated: Dec 4, 2023`
