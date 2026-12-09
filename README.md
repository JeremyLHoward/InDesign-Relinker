# InDesign Relinker

Find and relink missing files across one or all open InDesign documents, with subfolder searches, duplicate-match review, and saved search limits.

[Download latest release](https://github.com/JeremyLHoward/InDesign-Relinker/releases/latest) · [Project page](https://jeremylhoward.github.io/indesign-relinker/)

**Version 2.0.1** · Published December 9, 2026.

## What it does

- Search a selected folder and its subfolders, with an adjustable maximum depth.
- Relink missing files, update modified links from their current locations, or replace all eligible links across one or all open documents.
- Prefer exact filenames and optionally allow a different selected file format when no exact filename exists.
- Review proposed changes before applying them, choose between duplicate matches, or skip individual links.
- Set folder, entry, and time limits; remember those limits, subfolder depth, and recursion choice between sessions.
- Use Restore Defaults to reset the search limits. Partial searches require an explicit choice for every replacement.
- Cancel a search or stop applying changes, then inspect and save a detailed results report.

## What’s new in v2.0.1

Dialogs now use the centered “by Jeremy Howard” byline, a thin footer divider, and the website above the version at the left of the action buttons. The replacement picker and progress windows use the same treatment. Relinking behavior is unchanged.

The images below show v2.0.0; their branding predates this update.

## See it in action

Open any image to view it at full size.

### Flexible search settings

Choose documents, repair or replace links, search subfolders, select file formats, and set search limits.

[![InDesign Relinker Search, File Formats, and Search Limits tabs with annotated controls.](images/main-ui.jpg)](images/main-ui.jpg)

### Review before you relink

Review proposed changes, inspect match details, and apply only the changes you approve.

[![Review link changes dialog showing ready links, duplicate matches, an alternate extension, and unresolved files.](images/review-dialog.jpg)](images/review-dialog.jpg)

### Choose the right match

Compare folder locations when the same filename appears more than once, then confirm your replacement.

[![Two candidates with the same filename in different folders, with one selected for replacement.](images/multiple-matches-dialog.jpg)](images/multiple-matches-dialog.jpg)

### Know what changed

Inspect the results and save a detailed report of the run.

[![Relinker results report with successful relinks, unchanged links, search statistics, file paths, and Save report button.](images/report-dialog.jpg)](images/report-dialog.jpg)

## Installation

1. On the release page, expand **Assets** and download **indesign-relinker.zip**.
2. Unzip the download. In InDesign, open **Window → Utilities → Scripts**.
3. Right-click **User** and choose **Reveal in Finder** or **Reveal in Explorer**.
4. Put `InDesign Relinker.jsxbin` in the Scripts Panel folder.

## How to use it

1. Open the InDesign document or documents you want to process, then double-click InDesign Relinker.jsxbin in the Scripts panel.
2. In the Search tab, choose the current document or all open documents, select Repair links or Replace all links, and choose a replacement folder.
3. Set Include subfolders and Levels as needed. Enable alternate extensions only if you want to allow replacement formats to change.
4. Use File Formats to choose eligible formats and Search Limits to set folder, entry, and time limits. Click Find Matches.
5. Review the proposed changes. Choose a candidate for duplicate or partial-search matches, and skip links you want to leave unchanged.
6. Click Apply ready changes, inspect the results, optionally save the report, and review your documents before saving them.

## Requirements

InDesign (ExtendScript) · macOS and Windows.


## Search settings

The setup has **Search**, **File Formats**, and **Search Limits** tabs.

- **Repair links** can find replacements for missing links and update modified links from their current locations.
- **Replace all links** also searches for replacements for healthy links in the selected file formats. It changes link destinations; it does not copy or move files. Embedded files are excluded.
- **Levels** counts the selected folder as level 0 and its immediate subfolders as level 1. The initial maximum depth is **5**.
- Search limits initially allow **5,000 folders**, **100,000 entries** (files and folders), and **60 seconds**. **Restore Defaults** resets these three limits, leaving the subfolder choice and depth unchanged.
- The limits, depth, and Include subfolders choice are saved in an InDesign application label after **Find Matches** closes the setup dialog. Cancel in setup preserves the previously saved values; cancelling later at the preview does not undo saved preferences. Resetting InDesign preferences may remove them.

Supported format selections are JPG/JPEG, PNG, TIF/TIFF, GIF, BMP, AI, EPS, PDF, PSD, INDD, TXT, RTF, DOC/DOCX, and XLS/XLSX. Both original and replacement formats must be selected. Filename matching preserves case.

## Matching and partial searches

Exact filenames take priority. When alternate extensions are enabled, a file such as `Product.pdf` can replace `Product.eps` only if an exact `Product.eps` is not found. Multiple matches require your explicit choice.

The search skips hidden entries, aliases/symbolic links reported by ExtendScript, and common macOS package folders. If a depth, folder, entry, or time limit leaves locations unsearched, or a folder cannot be read, the preview identifies a **partial search**. Even a unique candidate must then be selected explicitly. Turning subfolder searching off intentionally limits the search to the chosen folder and does not itself count as a partial search.

## Cancellation and results

Cancel during a search or cancel the preview to leave document links unchanged. Cancelling while applying changes retains completed actions and stops the remaining actions. Documents are not saved automatically; inspect them before saving. Undo is available separately in each changed document.

The results distinguish successful changes, missing matches, skipped links, and failures. An operation can change a link before reporting an error, so inspect failed actions. Save the text report if you need the original and replacement paths.

Cancellation and the time limit take effect between filesystem or InDesign operations. A single slow folder read or link operation must return first; entry limits do not interrupt operating-system enumeration of a large directory.

## Compatibility and verification

Requires desktop Adobe InDesign with ExtendScript support. Development included hands-on InDesign use on macOS and simulated checks of matching, limits, cancellation, settings, and UI callbacks. Windows has not been tested. The v2.0.1 branding has not been visually tested in InDesign. The final encoded artifact was checked for encoding, wrapper syntax, and package integrity without running it in InDesign. Start with a copy of a document before using it on production work.

## Package contents

- `InDesign Relinker.jsxbin` — encoded script with a readable title, version, and author header.
- `README.md` — installation and usage instructions.
- `LICENSE` — MIT license.

The release contains the encoded script; the editable source is not included.

## Author and license

Created by [Jeremy Howard](https://jeremylhoward.github.io/). [LinkedIn](https://www.linkedin.com/in/howarddesigns/).

[MIT License](LICENSE) · Copyright (c) 2026 Jeremy Howard.
