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

From the **Home** screen, click a [[Fonds]] to navigate to the full record on the **View screen**. Editable fields are mainly found on the [Identity tab](#identity-tab).
- For the **Revisions / actions** tab, see [[Register Finding Revisions]] and [[Flag Actions for Follow-up (Fonds)]].

## Identity tab
The **Identity tab** provides access to descriptive fields in the centre pane; and to [Index terms](index-terms) in the right sidebar.

### Reference code
Unique fonds or collection identifier in the form `F-x`.
- Assigned during record creation
- Cannot be directly edited.

### Title
Fonds or collection title.
- For title standards, see [AtoM User Guidelines > Title proper](https://github.com/SFU-Archives/atom-guidelines-processing-resources/blob/main/archival-description/title-proper.md).

### Creator
Select `creatorID` from the drop-down list.
- List is generated from [[Agent]] records in the **Authority control module**.
- Click the `+` icon next to the field to create a new [[Agent]] record.

### Type of holding
Select "Fonds" or "Collection.""

### Type of creator
Select creator or collector type: "Corporate body," "Person," or "Family."

### Relation to SFU
Select the creator's relationship to SFU:
- `University`= department or body of SFU; the materials are public records subject to the FOI Act.
- `Campus community` = an organization affiliated with SFU, but not an official body (e.g. Student Society); a person who is a student, alumnus, faculty or staff member; a family that has a donor association with SFU.
- `Non-SFU` = any other corporate body, person or family.

### Status
Select the status:
- `Provisional` = identifier assigned, not yet described.
- `Published` = description published on [SFU AtoM](https://atom.archives.sfu.ca).
- `Superseded / obsolete` = identifier retired, description removed from [SFU AtoM](https://atom.archives.sfu.ca).

Records of S/O fonds and collections are left in the system to prevent `fondsRefCodes` from being re-used.
-  For retiring a fonds or collection, see [[Register Finding Aid Revisions]].

### Backlog priority
Select "High," "Medium," or "Low."
- For more on assigning backlog priorities, see the [[Assess Fonds Backlog]] section.

### Backlog exists?
Calculation field returns "Yes" or "No" depending on whether there are backlog [[URC Boxes|URC Box]] or [[AIPs|AIP]] registered to the [[Fonds]].

### Had monetary appraisal?
Check "Yes" if the fonds / collections has has a monetary apprraisal.
- There is a **Monetary appraisal** tab but this feature has not yet been developed (planned).

### Issues requiring action?
Select "Yes" or "No":
- `Yes` = there are issues requiring future action.
- `No` = no issues currently flagged.

See the [[Flag Actions for Follow-up (Fonds)]] page for more details.

### General note
Use for any other information, especially information about the management of the database record itself.

![Fonds identity tab](https://github.com/SFU-Archives/ais-database/blob/main/images/fonds/fonds-edit.png)

## Index terms
The `Index terms` portal lists all **Index terms** currently registered to the [[Fonds]].
- To delete an entry, click the `Delete` (trash can) icon in its row.

To add a new entry, click the `+ Add index` button at the bottom of the portal; this takes you to a **Data Entry** popup.
- Select a `Top term` in the left panel.
- Optionally, select a `Sub-term` in the right panel (sub-terms only appear when you select a top term).
- Click the `Add` button to register.
- The `Propose new term` button opens the Archives' internal wiki in a web browser window where you can suggest new terms.

Terms are structured by the [Archival Description Index Terms](https://github.com/SFU-Archives/taxonomies/wiki/Archival-Description-Index-Terms) taxonomy managed by the [[Taxonomy]] table in the **Authority control module**.

![Add index terms to a fonds](https://github.com/SFU-Archives/ais-database/blob/main/images/fonds/fonds-index-term.png)

`Last updated: Dec 4, 2023`
