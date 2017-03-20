## A Guide to Using the [Spatial Transcriptomics](https://www.spatialtranscriptomicsresearch.org/) Spot Detector

>NOTE: A modern browser with HTML5 support is required. Latest versions of Chrome, Firefox and Safari should work. JavaScript must be enabled.

>NOTE: A mouse is preferred over a trackpad for better usability, but is not required.

### Step One: Uploading Images
1. Select the desired Cy3 fluorescent image to undergo spot detection.

    >NOTE: The image may be cropped with the outer frame intact, but it must not be scaled down or rotated.

2. An HE image may also be uploaded if tissue detection is desired.

    >NOTE: The two images must be aligned.

3. Click "Upload Image" (takes a minute or two).

![](http://hej.kim/st/upload.png)

### Step Two: Spot detection

1. Drag the lines to onto the outer "frame" of the spots, making sure that the lines intersect through approximately the middle of the spots.

    >NOTE: Move around the image with right-click (or Ctrl+click). Use the scroll-wheel or the zoom buttons to zoom.

2. Click "Detect Spots" (takes a minute or two).

![](http://hej.kim/st/detection.png)

### Step Three: Spot Adjustment
1. The detected spots are initially shown in semi-transparent red.
    The color and opacity may be adjusted to your preference.
2. Navigation:
    1. Move around the image with right-click (or Ctrl+click).
        Use the scroll-wheel or the zoom buttons to zoom.
    2. Select spots with left-click.
        Add to the current selection by holding in shift and selecting additional spots.
    3. Move selected spots with right click (or Ctrl+click).
    4. Delete selected spots using the "Delete selected spots" button.
3. If the HE image has been uploaded, then spots within the tissue boundaries can be automatically selected by clicking on the "Select spots within tissue" button (takes a minute or two).
4. Missing spots may be added by clicking the "Add Spots" button and left-clicking where they should be placed.
    Return to the selection mode by clicking on the "Finish adding spots" button.
    ![](http://hej.kim/st/adjustment.png)
5. Export the spot values:
    1. Click on the export tab.
    2. Choose whether to export all spots or only the current selection.
    3. Choose whether the coordinates should be in pixel coordinates relative to the HE image, or relative array coordinates.
    4. Click "Export Spot Data".
        
    ![](http://hej.kim/st/export.png)
