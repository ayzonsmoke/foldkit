# Foldkit

**[Open Foldkit in your browser](https://ayzonsmoke.github.io/foldkit/)**

Turn a messy folder into a clean ZIP. Preview every rename, choose which duplicate to keep and inspect the folder structure before downloading. Your original files stay in place.

## Try it in a minute

1. Open the app with its seven sample files. Select **Duplicates** to inspect the repeated illustration.
2. Pick **Numbered handoff** and use the sort arrows beside Search to choose **Largest first**. The largest retained file becomes Asset-001.
3. Select the folder icon for a preview. Check **Include file list** if you want a CSV mapping the original paths to the exported names.
4. Select **Export ZIP**. The sample produces six files plus the optional CSV. Drop in your own files to replace the samples.

## Useful combinations

| Task | Settings |
| --- | --- |
| Organize client documents | Group by shared keywords to collect files with a repeated word in their names. Review the Other folder before export. |
| Archive photos | Select Photo archive. Dates come from file modification times, which can differ from camera dates. |
| Keep folder structure | Select Keep original names. This also turns off duplicate skipping. Empty folders are omitted. |
| Rename a sequence | Sort by name for natural numbering, then customize the prefix with `{n}` or `{date}`. |

The search box and preview tabs filter the display only. Export includes all retained files. Click a file to edit its name or remove it from the batch. Use Ctrl+Z and Ctrl+Y to undo and redo.

## Privacy and limits

File processing runs in the tab. Foldkit makes no file uploads. A saved recipe stays in browser storage and replaces the previous saved recipe. Reloading clears the batch and undo history. Use **Save offline** to download the self-contained HTML file and open it locally in Edge or Chrome.

Imports support up to 10,000 files. Exports accept up to 1 GB of retained input before compression. Available memory may impose a lower limit. Duplicate detection compares contents byte for byte. Conflicting output names receive a numeric suffix. Review the CSV before sharing it since it includes original filenames and relative paths.

## Run locally

Open `index.html` directly. No build step, package installation or server is required. The file includes [fflate](https://github.com/101arrowz/fflate) and [Lucide](https://github.com/lucide-icons/lucide) with their license notices.
