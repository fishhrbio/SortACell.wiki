# Getting started

Install Python 3.12, Node.js 24, and pnpm 11.25.0. The [repository README](https://github.com/fishhrbio/SortACell#run-locally) has commands for Windows PowerShell, macOS, and Linux. Start the local service and open [SortACell](http://127.0.0.1:8000).

## Try the generated field

1. Select **Load synthetic demo**. The **Demo / synthetic** label identifies the generated field.
2. In **Map channels**, choose **0 · Synthetic DNA** as the nuclear channel. Use the default DNA-content preset and T0/Z0.
3. Select **Analyze nuclei**. An analysis run stores masks, source coordinates, features, and suggestions.
4. Select a nucleus in the image or queue, then check the suggestion, measurements, and quality flags.
5. Correct one label and exclude a different nucleus with a reason. Set the filter to **Reviewed** to see both decisions.
6. Name and save the session. Reload the page, choose the session, and select **Reopen**.
7. Download CSV and JSON. Both use the active filter.

## Supported images

- Self-contained grayscale TIFF or OME-TIFF with YX and optional T, C, and Z axes. Choose one series and plane. Ordinary TIFF requires axis confirmation.
- Limits are 64 MiB per upload, 128 MiB per decoded series, 4 million pixels per plane, and 5,000 segmented objects.
- RGB samples, external OME components, unknown stack axes, and tiled whole-slide workflows are outside the supported subset. Compression support depends on the TIFF codec.
- OMERO users can start with a single-file OME-TIFF export. [Official OMERO export overview](https://www.openmicroscopy.org/omero/features/export/)

Continue with the [review workflow](https://github.com/fishhrbio/SortACell/wiki/Review-Workflow).