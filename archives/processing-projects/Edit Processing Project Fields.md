**Sections:**
- [[Processing Project]]
- [[Create a New Processing Project Record]]
- **Edit Processing Project Fields**
- [[Update Accession Status]]
- [[Remove Processed URC Boxes]]
- [[Create New Storage Records (Outputs)]]
- [[Relocate Original Records (Call-Out Forms)]]
- [[Create Clamshell Box Dividers]]
- [[Generate Processing Project Statistics]]
- [[Processing Project: Reports and Actions]]
- [[Processing Project: Database Structure]]

From the **Home** screen, click a [[Processing Project]] to navigate to the full record on the **View screen**. Editable fields are found on the [Identity tab](#identity-tab) and the [Notes tab](#notes-tab).

## Identity tab
The **Identity tab** provides in the centre pane fields for describing the project; and in the right sidebar statistical summary fields.

### Processing project ID
Unique serial number automatically assigned by the database on record creation in the form "PPR-x".
- Field cannot be directly edited and should not be changed, as it is used to establish relationship to records in other database tables.

### Name
Enter a brief descriptive name for the project.

### Fonds affected
List all fonds processed as part of the project.
- Enter the full fonds number, including F- prefix.
- Typically a Project only applies to one fonds, but there may be several, e.g. if the archivist decides that an accession in fact includes records that belong in different fonds.
- If there are multiple fonds, use commas to separate entries, e.g. "F-10, F-291".

### Accessions
List all accessions processed by the project.
- Enter the number in the form "YYYY-NNN".
- If there are multiple accessions, use commas to separate entries.

Click the `Edit` icon (pencil) for an interface that allows you to select / add accessions.
- The popover shows all unprocessed `Accessions` registered to the fonds listed in `Fonds affected` field.
- Select an `Accession` and it will be added to the list.
- Greyed out entries have already been added.

### Description
Provide a brief description of the project.

### Archivist responsible
Name of the Archives' staff responsible for processing project.

### Date started
Date the project started.

### Date completed
Date the project was completed.

### Status
Current status of the project
- "In progress" or "Completed".

Click the `Mark Completed` button to update the `Status` and `Date completed` fields with "Completed" and current date respectively.

### Statistical summary fields (sidebar)
The sidebar on the right shows a high-level summary, comparing extent received with final outputs for both analog and digital records.
- Totals derive from the values registered on the **Stats** tab.

![](https://github.com/SFU-Archives/ais-database/blob/main/images/processing-project-identity.png)

## Notes tab
Data entered in the **Notes tab** will appear in the *Processing Report* for the fonds collection file. The *Processing Report* is intended to convey information beyond what is in the finding aid in order to aid future archivists in managing the fonds and understanding past management actions.
- Ideally, much of this information is already in the AtoM archival description, but some of it may not appropriate for public dissemination (too detailed, internal or confidential).
- Generally do not repeat information that is included in the finding aid.
- It is fine to leave fields blank if there is no need for them.

### Appraisal
Discuss appraisal issues and how they were resolved.
- Document materials not selected during processing (destroyed or returned to donor).

### Transfer
Typically used only with digital materials.
- Discuss issues relating to the transfer of the materials (e.g. scripts used to export data from their native systems).

### Arrangement
Give information about the rationale for arrangement decisions if more information is needed beyond the **Note on arrangement** in the finding aid.

### Preservation
Document conservation actions undertaken on specific materials.
- Flag conditions that require monitoring or may need future actions.

### Rights
Use for information relating to access restrictions or copyright, again only if it goes beyond what is already in the finding aid.

### Exhibits
Highlight materials that could be used in phyiscal or virtual exhibits.

### General note
Any other relevant information.

![](https://github.com/SFU-Archives/ais-database/blob/main/images/processing-project-notes.png)

`Last updated: Dec 1, 2023`
