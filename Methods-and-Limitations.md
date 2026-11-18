# Methods and limitations

## Measurements and masks

The service inspects TIFF metadata with tifffile and reads a selected 2D plane from a bounded series. Version `gaussian-otsu-components-v1` smooths the nuclear image with a Gaussian filter (sigma 1 px), thresholds it with Otsu, fills holes, labels 8-connected components, and removes components smaller than 60 pixels. Mask contours use the preview’s pixel coordinate system.

Feature version `raw-bg-v1` measures the raw plane. Background is the median outside retained labels. Integrated signal sums max(raw minus background, 0) inside each mask. The optional marker mean is measured over the same mask in the mapped marker channel. Fluorescence measurements are in instrument-dependent units.

Border objects, masks with over 1% of pixels at the maximum integer storage value, low solidity, and unusually large area are flagged. The baseline may merge touching nuclei. An instrument may clip below the storage maximum.

## DNA-content suggestions

The synthetic OME-TIFF contains 48 generated nuclei, a separate marker channel, and a deliberately saturated object. The demo reference is the lower quartile of measured synthetic signal.

For a real image, confirm quantitative suitability and supply a positive G1 integrated-signal reference with dataset scope and provenance. Calibration is restricted to the exact source hash, series, T/Z plane, channels, and preset. The provisional DNA rule assigns G1-like for ratios 0.8–1.2, S-like for >1.2–<1.8, and G2/M-like for 1.8–2.2. Flagged or out-of-range objects stay uncertain. The application exposes no calibrated probability.

DNA amount alone cannot separate G0 from G1 or G2 from M. The masks represent nuclei. [Roukos et al., 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC6318798/)

## Validation still required

Evaluate on a representative de-identified real dataset with acquisition details and independently reviewed masks and labels. Keep related fields from each acquisition or sample together when splitting calibration and evaluation sets. Report segmentation overlap and missed or merged nuclei separately from per-class agreement, uncertainty and exclusion rates, and review time.