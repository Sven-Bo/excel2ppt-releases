# Excel2PPT Add-in 1.0.3

Fix release for **PPT Setup**.

- No more green error triangles on empty rows, on Fixed text values such as "Q3 2026" or "2026", or on cell references such as 'Report'!D5 in Source. Setup tables made with 1.0.2 are repaired when you click Setup, Refresh sources, Add selection, Add row or Export.
- With a filter on the setup table, **Add selection**, **Add row** and **Demo sheet** now write every value into the right column. The filter is cleared so the new row is visible, and hidden empty rows are skipped.
- **Add selection** no longer captures cells on PPT Setup itself, and explains chart sheets: move the chart onto a worksheet first. Adding the same cells again reuses their source instead of creating a "(2)" entry.
- A hidden PPT Setup sheet is shown again by Setup, Add selection and Add row.
- Rows with a note in your own extra column are no longer treated as empty, and your extra columns no longer get the Export dropdown.
- Charts and shapes keep working after you rename their sheet. **Refresh sources** updates the Source names and removes the old ones.
- **Text from cell** exports the displayed value even when the column is too narrow (###) or hidden.
- Setup and Refresh sources work when the workbook structure is protected.
- Dimensions typed as text, such as 600.5 or 600,5, are read the same on every Windows language.

Save your work, close Excel, and run **Excel2PPT-Setup.exe** to update. Your setup tables and settings are kept.

## 1.0.2

Easier rows in PPT Setup, and a fix for **Add selection**.

- New **Add row** button next to Add selection: adds an empty row and selects its Source cell, so you pick the source from the dropdown.
- **Create setup** now starts with five empty rows. **Add selection** fills the next empty row before adding a new one. Empty rows are ignored by Export and don't count toward the Free limit.
- Add rows the Excel way too: type or paste below the table, or press Tab in the last Export cell. These rows get the dropdowns and work like rows added by the buttons.
- The two hidden internal columns moved from J:K to A:B, so Tab from Export adds a row instead of jumping into hidden cells. Setup tables from 1.0.0 and 1.0.1 keep working and are updated the first time you click Setup, Refresh sources, Add selection or Add row.
- A hint above the table: "Add rows with Add selection or Add row, or just type below the table."
- **Add selection** no longer stops with "Couldn't finish the workbook operation (0x800A03EC)" when a chart or shape is selected. Excel refuses to update the PPT Setup dropdowns while an object is selected; Excel2PPT now works from a cell first. **Refresh sources** with a chart selected is fixed too.
- If the table was narrowed with its resize handle, Setup, Refresh sources and both Add buttons restore the hidden columns instead of showing "Index was outside the bounds of the array".

Save your work, close Excel, and run **Excel2PPT-Setup.exe** to update. Your setup tables and settings are kept.

## 1.0.1

Fix release for **Editable chart** exports.

- **Editable chart** now reliably pastes charts as native PowerPoint charts with the workbook embedded, so **Edit Data** works without the source file. Before, the export could stop with "PowerPoint did not confirm one completed chart paste" or "PowerPoint linked this chart instead of embedding it", most often on the second chart of a slide.
- Picture, Linked chart and text exports are unchanged.

Save your work, close Excel, and run **Excel2PPT-Setup.exe** to update. Your setup tables and settings are kept.

## 1.0.0

Export Excel ranges, tables and charts to PowerPoint from the Excel2PPT ribbon. This update remains version **1.0.0**.

- Check for updates from About in the Resources group. The check starts immediately. The window has a single primary action beside Close, with daily automatic checks and an Update available ribbon button. Automatic checks start on. Saved preferences are respected. Downloads and installation remain your choice.
- One workbook setup table with source dropdowns and export options.
- Compact settings with full-width file paths and consistent Browse buttons.
- New slide layout has hover guidance explaining PowerPoint placeholders and why Blank is recommended for Excel exports.
- Large ribbon icons are restored. Demo has its own Examples group, and Resources sits at the far right with Documentation and About. About includes the installed version, documentation, support and website links, plus a copyright credit for Bosau Digital L.L.C.
- Saved-export success messages include Open folder alongside Done, while keeping review warnings visible.
- Output names can be fixed or read from a single cell or named range, with a filename preview in Settings. Each export reads the current cell result. Missing cells, formula errors and invalid filenames show clear guidance before export.
- Settings labels templates and active-presentation updates as Pro for Free users, explains the requirement immediately, and prevents saving those destinations until Pro is active.
- Export checks identify the specific Pro feature in use, such as templates, editable charts, linked charts or text replacements, with a matching fix.
- Free exports up to **five enabled picture rows** to a new presentation, with no watermark or time limit.
- The mini tutorial and bundled business workbook work in Free by default.
- New mini tutorial sheets place Total revenue directly below the single-cell heading. Existing demo sheets and edits are preserved.
- A quarterly business review includes fictional sales data, live formulas and five prepared export rows across four slides. Two borderless native Excel charts share one slide, with a shorter Start here guide.
- The demo PPT Setup table now has consistent borders, native alternating row shading and header filters, with wider placement columns.
- A completed business presentation and matching optional Pro template replace the old template files in the installer.
- Fixed the missing embedded images for the examples folder and fresh-copy commands in the Demo menu.
- Dimension Finder with two-decimal placement values and corrected sizing after monitor DPI changes, without needing to click a button first.
- Export preflight, clear setup guidance and highlighted review warnings.
- Free/Pro comparison now labels Pro picture exports Unlimited, with a gold upgrade crown and a single Get Pro checkout.
- License activation with Personal and Team device allowances.
- Active licenses show a simple green License active panel, without hardcoded user or device allowances. The encrypted saved key is restored masked when reopening License, with an option to reveal it. Deactivate license replaces Use Free and confirms removal from this computer.
- Fixed overlapping license-window controls after activation. Updates now return to the dialog's own UI thread and DPI context, and unsuccessful checks keep the entered key available for retry.
- License checks use a dedicated TLS 1.2 connection so older Excel host networking settings do not block valid keys. Connection failures show verification guidance instead of implying the key is invalid.

Pro adds unlimited pictures per export, templates, editable and linked charts, text replacement and updating the open presentation. Personal and Team have the same features. Exceeding the Free limit stops the export and explains how to reduce the selection or upgrade.

## Install or update

Save your work, close Excel, and run **Excel2PPT-Setup.exe**. Reopen Excel and select **Excel2PPT > Demo > Open demo workbook**. Click **Export** for its first four-slide presentation. If you already opened an earlier demo, choose **Create fresh demo copy** to get the updated layout while keeping your previous files. Run this installer to update an earlier 1.0.0 installation.

Requires desktop Excel and PowerPoint on 64-bit Windows, with .NET Framework 4.8 or later. Both 32-bit and 64-bit Excel payloads are included. This installer is unsigned; Windows or organization policy may block it.

## Demo menu and working copies

**Add demo sheet** inserts a small tutorial into your current workbook. **Open demo workbook** opens the complete business example. Its workbook, template and completed presentation are copied together into **Documents > Excel2PPT > Examples > Business review**. Reopening preserves edits; **Create fresh demo copy** uses a separate folder. Older Demo folders are kept. The installer opens the same examples location.

Automated entitlement, file-handling, package and isolated dialog checks are used for this build. Business workbook formulas and saved source mappings are verified, and presentation files are structurally checked and rendered. Live Office export, clean-machine installation and purchase/refund verification have not been performed for this build.
