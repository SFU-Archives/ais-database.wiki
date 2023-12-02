**Sections:**
- [[Processing Project]]
- [[Create a New Processing Project Record]]
- [[Edit Processing Project Fields]]
- [[Update Accession Status]]
- [[Remove Processed URC Boxes]]
- [[Create New Storage Records (Outputs)]]
- [[Relocate Original Records (Call-Out Forms)]]
- [[Create Clamshell Box Dividers]]
- **Generate Processing Project Statistics**
- [[Processing Project: Reports and Actions]]
- [[Processing Project: Database Structure]]

## Stats tab
The **Stats tab** allows you to view / edit / add statistical extent statements.
- Entries record extents before and after processing and can be used to calculate the overall reduction or growth of extent / volume as a result of processing.
- Extents of paper files are typically reduced after processing, while the size of digital materials may increase because of normalization (creation of additional preservation and access copies).
- Existing entries can be edited by clicking the pencil icon or deleted by clicking the trash can icon.

Click the `Calculate stats from input / output` button to automatically create stats entries.
- The AIS will create entries for inputs ([URC Boxes|URC Box]) and each type of output ([[Container|Container]], [[Objects|Object]], [[AIPs|AIP]]).

To add stats manually, click the `Add stats manually` button in the portal footer bar.
- The AIS routes you to a dedicated Data Entry screen.
- The sidebar on the right side of the Data Entry screen shows all existing entries.
- Click an entry to navigate to it for further editing.

![](https://github.com/SFU-Archives/ais-database/blob/main/images/processing-project-stats.png)

## Data entry fields
`Phase`
- Indicates whether the material represents input ("before processing") or output ("after processing").

`Type of stat`
- Defaults to "Manually added"

`Type of material`
- Use the drop-down list to indicate the type of material.
- Select `Other...` if none of the options seems appropriate and enter a brief descriptor.

`Count`
- Number of items.
- If `Type of material` is a kind of box, the AIS will calculate a linear extent.

`Digital size`
- If `Type of material` relates to digital storage, give the total size.
- Some physical carriers (e.g. optical disks) can have both a `Count` (e.g. 4 optical disks) and a `Digital size`.
- For AIPs, use the total AIP size, including DIP if stored.

`Note`
- Any other information relating to the extent statement.

![](https://github.com/SFU-Archives/ais-database/blob/main/images/processing-project-stats-manual.png)

`Last updated: Dec 1, 2023`
