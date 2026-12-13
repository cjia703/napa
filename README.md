<h1 align="center">Napa - Wine Cellar Inventory Manager for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat" alt="Version 2026"></p>

<p align="center"><i>Napa - wine cellar software, bottle inventory tracker, tasting notes manager, cellar reports</i></p>

<p align="center"><img src="./assets/cover.png" alt="Napa on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Open the Setup Guide</h2>

<p align="center">
  <a href="https://cjia703.github.io/napa/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Napa

Napa is a Windows desktop application from the Napa project for managing a wine cellar. It tracks bottles, records tasting notes, and produces cellar reports for home collectors and small vineyards.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz |
| RAM | 4 GB | 8 GB |
| GPU | DirectX 10 compatible | DirectX 11 compatible |
| Storage | 250 MB free space | 500 MB SSD space |
| Cellar size | Up to 500 bottles | 5,000+ bottles |

## Recipes

### Recipe 1: Add a new bottle to your cellar
​
Register a single purchase so it appears in inventory and reports.

1. Open the Cellar menu and choose Add Bottle.
2. Fill in producer, vintage, varietal, region, and bottle count.
3. Set the storage location (rack, bin, or fridge) and purchase price.
4. Click Save to write the entry to the cellar database.

**Gotcha:** Leaving vintage blank creates a non-vintage record that will not sort with vertical vintages.

### Recipe 2: Record a tasting note

Attach a dated tasting record to a bottle you have opened.

1. Select the bottle in the Cellar list.
2. Click Add Tasting Note in the detail pane.
3. Enter date, score, aroma, palate, and finish notes.
4. Save the note to link it to that bottle record.

**Gotcha:** Tasting notes stay attached to the bottle entry, so remove a note before deleting the bottle it belongs to.

### Recipe 3: Import bottles from a CSV file

Load an existing spreadsheet inventory into Napa in one pass.

1. Open File > Import > From CSV.
2. Browse to your file and map each column to a Napa field.
3. Preview the first rows and fix any mismatched columns.
4. Click Import to add all bottles to the cellar.

**Gotcha:** Header names must match Napa's field labels exactly, or the mapping step will skip that column.

### Recipe 4: Export a cellar report to PDF

Produce a printable inventory summary for insurance or sharing.

1. Go to Reports and pick Cellar Inventory Summary.
2. Choose the date range and filter by region or varietal.
3. Set grouping and sort order on the report options panel.
4. Click Export and save the file as PDF.

**Gotcha:** Very large cellars can take a minute to render, so wait for the export to complete before closing the window.

### Recipe 5: Track bottles you have consumed

Update counts when you open or give away a bottle.

1. Select the bottle entry in the Cellar view.
2. Click Consume and enter the number of bottles removed.
3. Add an optional reason such as opened, gifted, or damaged.
4. Confirm to adjust the remaining count.

**Gotcha:** Setting the count to zero hides the bottle from active inventory but keeps its history in reports.

### Recipe 6: Back up and restore your cellar database
​
Keep a safe copy before upgrades or moving to another PC.

1. Open File > Backup Cellar and choose a destination folder.
2. Confirm the backup file name and click Save.
3. To restore, use File > Restore Cellar and select the backup file.
4. Confirm the restore and let Napa reload the database.

**Gotcha:** Restoring replaces the current cellar, so back up the live database before restoring an older copy.

## FAQ

### Can I store multiple bottle sizes in one entry?

Yes. Each bottle record has a format field for standard, magnum, and other sizes, and reports group by format when you enable it.

### Does Napa work with a barcode scanner?

Napa accepts keyboard-wedge scanners on Windows. Scan into the barcode field in the Add Bottle dialog to fill the label automatically.

### Where does Napa keep the cellar database file?

The database is stored in the Napa application data folder. Use File > Backup Cellar to save a copy to any location you prefer.

### Can I share one cellar file between two computers?

You can copy or restore the backup file to a second PC. Napa does not sync live between machines, so avoid editing both copies at once.

## Notes

Napa is an independent Windows desktop project. Windows is a trademark of Microsoft Corporation. Wine region and varietal names are used for identification only.

<!-- m:af295f1464 -->
