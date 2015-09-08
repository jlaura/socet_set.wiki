# Image Control Stage 3: Absolute Orientation
## Overview

The objective of this stage is to better align the stereo model to the
surface topography represented by the MOLA tracks. This step is highly
subjective in nature and the analyst should look for “trends” in the
stereo model not fitting the altimetry tracks. The goal will be to look
for shifts in the XY plane and to identify the movement required to make
the entirety of the stereo coverage align the tracks properly through
the use of horizontal control gathered from the MOLA Tracks.

Subjectively picking horizontal control is not an exact process, so we
will use a *single* horizontal control point to translate the stereo
pair in alignment with the MOLA Tracks. Using more than one horizontal
control point can distort (buckle, twist, stretch) the stereo model if
multiple points are inaccurate.

If there are not adequate MOLA Track data for horizontal control (either
the MOLA tracks are too sparse, or the terrain is too flat to tie a
feature to an XY location) we will stop the controlling process and use
the “dead-reckoning” results of the Vertical Alignment. (Note that in
the Vertical Alignment, horizontal positioning is controlled by holding
the nadir-most image, and accurate to the level of the nadir-most
image’s position and pointing accuracy.)

NOTE:

1.  In this procedure, we will use the Feature Extraction, Coordinate
    Measurement and Multi-Sensor Triangulation tools. Many windows will
    be open, so try to arrange them on the console monitor to allow easy
    access between tools.

2.  You may also encounter erroneous MOLA Tracks that appear out of
    alignment with surrounding tracks. The erroneous tracks should
    be ignored.

## Evaluate MOLA Tracks for Horizontal (XYZ) Control


1.  From the SOCET SET menu bar, select `Extraction > Feature >
    Feature Extraction`.

    ![](../media/image240.png)

2.  From the Feature Extraction window select `File > Open FDB…`.

    ![](../media/image241.png)

3.  Select `<ProjectName>_mola_tracks`, and press `OK`.

    ![](../media/image242.png)

4.  Make sure Auto-Draw is on. Press the `Auto-Draw` icon until it
    appears in a depressed state.

    ![](../media/image243.png)

5.  Using the Zoom In or Zoom out buttons on the TopoMouse, set the Zoom
    Level to 16:1 in order to have an overview of the relief of the
    tracks and the relief in the stereo model.

    ![](../media/image244.png)

6.  Roam the stereo model to discern if horizontal movement of the
    stereo images would better align the stereo model to the altimetry
    (e.g., MOLA) tracks.

    > Note: The images loaded must be from the Vertical Alignment solution so that the tracks are closer to the stereo surface vertically.

    ![](../media/image245.png)

7.  **If no trend in terrain shift can be identified, then the Image
    Control process is complete. Close the Feature Extraction window,
    and SKIP to 20 Epipolar (Pair-Wise) Rectify Controlled Images.**

## Determine Horizontal Control Point

Continue on in Feature Extraction to identify a horizontal control point
as follows:

1.  Roam the stereo model and visually correlate a distinguishable trend
    in one of the MOLA tracks (e.g., the tracks going over a ridge),
    with a distinguishable feature in the stereo model (e.g., a ridge).
    Zoom-In and Zoom-Out during the search for these features.

2.  In the identified trend, choose a single MOLA track point to `tie`
    to a distinguishable correlated feature in the stereo model.

3.  From the SOCET SET menu bar, select `Tools >
    Coordinate Measurement`. (We will use Coordinate Measurement to
    store the coordinates of the MOLA Track point to be used for
    XYZ control.)

    ![](../media/image246.png)

4.  On the View1 (stereo display window), press the `Refresh Graphics`
    icon to remove the anchor point drawn by Coordinate Measurement.
    Wait for the MOLA Tracks to re-draw.

    ![](../media/image247.png)

5.  In the Feature Extraction window, hold the Edit icon down to display
    a menu of available `Edit Tools`. Select the `Select` tool.

    > Note: The Edit icon will now appear as a white arrow and should be
    seen in a depressed state. The extraction cursor on the stereo
    display has also changed in color to white.

    ![](../media/image248.png)

6.  Move the extraction cursor close to the MOLA Track point of interest
    (i.e., the one that is correlated with a feature in the
    stereo model.) Zoom to 1:1 and refine the placement of the
    extraction cursor if needed.

    ![](../media/image249.png)

7.  Press the Left Mouse button on the TopoMouse to select the
    track point.

    ![](../media/image250.png)

    The extraction cursor will jump to the MOLA Track point, and the
    selected track point will be displayed as white.

    ![](../media/image251.png)

8.  **DO NOT MOVE THE TOPOMOUSE**. (If you think you moved it, re-select
    the track point before proceeding.) On the Coordinate Measurement
    window, select Capture Point. This will record the longitude,
    latitude and elevation of the selected MOLA track point in the
    report section of the Coordinate Measurement window.

    ![](../media/image252.png)

9.  On the Coordinate Measurement Tool window, select “Options” >
    “Move To Point”.

    ![](../media/image253.png)

    The `Move To Point` window will appear, populated with the
    coordinates of the MOLA Track point.

    ![](../media/image254.png)

## Absolute Orientation Setup

1.  From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](../media/image255.png)

2.  Select `File > Save Triangulation File As…` in the Automated
    Triangulation window.

    ![](../media/image256.png)

3.  In the pop-up window, enter `<ProjectName>_Abs_XYZ_Ctrl`, and
    press `OK`.

    ![](../media/image257.png)

4.  Press `Setup` on the Automated Triangulation window. We will be
    setting up image parameters for an Absolute Orientation (where both
    images will be allowed to adjust.)

    ![](../media/image258.png)

5.  In the Setup window, select the oblique image of the stereo pair,
    and press `Image Data…`.

    ![](../media/image259.png)

6.  Insure the Adjustable Image Parameters are as shown, Press the radio
    button for `All Images`, and then press `OK`. (These adjustable
    parameters will be copied to the nadir-most image.)

	![](../media/image260.png)

 	| Parameter | Accuracy |
 	|-----------|----------|
	| IT pos. bias |  100 m |
	| CT pos. bias |  100 m |
	| Radial pos. bias | 10 m |
	| IT vel. bias  | 13 m/s |
	| CT vel. bias  | 13 m/s |
	| Radial vel. bias | 1.3 m/s |
	| Kappa bias  | 0.1 degree |

## Measure Horizontal Control Point

1.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](../media/image261.png)

2.  Press `Settings` in the Interactive Point Measurement (IPM) window.

    ![](../media/image262.png)

3.  In the Settings for IPM window, make sure the `Auto Img List` box is
    checked, then press `Close`.

    ![](../media/image263.png)

4.  Right Click in the Point ID field, and Select `Add` in the
    pop-up window.

    ![](../media/image264.png)

5.  IPM will automatically scroll to the bottom of the list to where the
    new point is added. Double left-click on the Point ID of the new
    point to enable editing the default id. Replace the current id
    (e.g., 16) with XYZ and press the enter key.

    ![](../media/image265.png)

6.  For this new point, click on its Type field (i.e., the box that says
    Z Ctrl) to bring up the Point Type Options. Select `XYZ Ctrl` from
    the list of options.

    ![](../media/image266.png)

7.  From the Move To Point window, Copy the Longitude, Latitude and
    Elevation coordinates, and Paste them into the Coordinates fields
    for the XYZ point. Make sure not to leave behind any negative signs.
    (Alternatively, you can copy the captured coordinates listed in the
    Coordinate Measurement window.)

    ![](../media/image267.png)

8.  Set the Accuracy values for the Longitude, Latitude and Z
    coordinates to 1 meter each. (We are going to hold to this
    coordinate tightly.)

    ![](../media/image268.png)

9.  On the Move To Point window, press `Move To Point`. This will move
    the extraction cursor to the location of the selected MOLA
    Track point. (The selected track point will still be colored white.)

    ![](../media/image269.png)

10. Place the extraction cursor on the feature in the stereo model you
    want to correlate with the selected track point. (Make sure the
    extraction cursor is on the ground.)

    In the following figure, the area circled in red shows an example of
    a selected track point (the white x), and the location of a feature
    to correlate with the track point (the center of the yellow
    extraction cursor).

    ![](../media/image270.png)

11. In the IPM window, lock the Left image by checking the Lock box.

    ![](../media/image271.png)

12. Refine the parallax removal (at ground level) by moving the Right
    image only. In other words, put the dot on the ground.

13. Press `Sample` on the IPM window to collect the point measurement.

    ![](../media/image272.png)

14. Press `Save` on the IPM window to write the measurement to disk.
    Then press `Close`.

    ![](../media/image273.png)

15. Select `File > Exit` on the Automated Triangulation window.

    ![](../media/image274.png)

## Iterative Steps to Fine-Tune XYZ Control Point

The following steps, preceded with \*\*, are iterative. The process
stops when you have established an XYZ Control point that aligns the
stereo model to the MOLA tracks at a level that meets your needs.

### \*\*Restore Original (A-Priori) Support Files

1.  Open Windows Explorer. Navigate to
    `D:\\DATA\\<ProjectName>\\<ProjectName_Original`, select all
    the files in the folder, and Copy them.

    ![](../media/image275.png)

2.  Move up one folder so you are now in `D:\\DATA\\<ProjectName>`,
    and paste the files.

    ![](../media/image276.png)

3.  In the pop-up window, check the box in the lower left corner to “do
    this for the next 3 conflicts”, then select `Copy and Replace`.

    ![](../media/image277.png)

4.  Close the Windows Explorer window.

### \*\*Bundle Adjust

1.  From the SOCET SET menu bar, select `Preparation > Multi-Sensor
    Triangulation`

    ![](../media/image278.png)

2.  In the Automated Triangulation window, press `Solve`. (Note that
    `<ProjectName>_Abs_XYZ_Ctrl` was automatically loaded.)

    ![](../media/image279.png)

3.  Press `Yes` on the pop-up to overwrite back up files.

    ![](../media/image280.png)

4.  Press `Start` in the `Simultaneous Solve` window.

    ![](../media/image281.png)

5.  If the Image Pixels RMS has not `blown up` (e.g., it is under 1
    pixel), press `Save` on the simultaneous solve window.

    > Note: Because finding the image location of the XYZ (track) point is
    iterative, getting a “perfect” solution at each iteration is
    not efficient. Later on we will evaluate the individual
    point errors.

    If the Image RMS is more than 1 pixel, the likely problem is that
    the XYZ Control point is mis-measured or has an error in
    its Coordinates. To check it, press “Close” on the “Simultaneous
    Solve” window; select “No” for saving files, then go back into IPM
    to check the XYZ point.

    ![](../media/image282.png)

6.  Press `Yes` on the Done pop-up window.

    ![](../media/image283.png)

7.  Press `Close` on the Simultaneous Solve window.

    ![](../media/image284.png)

### \*\*Re-Load Images

It is necessary to Re-Load the images in order to view the stereo images
with the results of the horizontal adjustment.

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](../media/image285.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](../media/image286.png)

3. Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](../media/image287.png)

4.  Press `Load`.

	![](../media/image288.png)

5.   Press `Close`.

	![](../media/image289.png)

### \*\*Evaluate Horizontal Shift of Stereo Model

1.  Roam the stereo model to evaluate the new alignment of the stereo
    model to the MOLA Tracks. Now that the stereo model is closer to
    truth, it should be easier to decide how to further move the stereo
    model to better align it with the MOLA Tracks. You will have three
    options:

    a.  If you want to **tweak the placement** (image measurement) of
        the currently selected track point:  **GO TO 19.6.5 Re-Position Current Horizontal
            Control Point.**

    b.  If you want to **select a different track point** for horizontal
        control:  **GO TO 19.6.6 Select Different Horizontal Control Point**

    c.  If the **alignment is satisfactory**:
    
      1.  Press `Close` on the `Move to Point` window.

          ![](../media/image290.png)

      2. Select `File > Exit` on the Coordinate Measurement window.

        ![](../media/image291.png)

      3. Select `File > Exit` on the Feature Extraction window.

        ![](../media/image292.png)

      4. **GO TO 19.7 Update Vertical (Z) Control.**

### \*\*Re-Position Current Horizontal Control Point

1.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](../media/image293.png)

2.  Use the Scroll Bar to the right of the point list, and scroll to the
    bottom of the list. Click on the Point ID of the XYZ Control point
    to select it. (IPM will move the stereo display to the
    measured point.)

    ![](../media/image294.png)

3.  Un-check the boxes in the `Measured` field for both images. (This
    will also unlock both images so that point can be measure at
    another location.)

    ![](../media/image295.png)

4.  Place the extraction cursor on the new location/feature in the
    stereo model you want to correlate with the selected track point.
    (Make sure the extraction cursor is also on the ground.)

5.  In the IPM window, lock the Left image by checking its Lock box.

    ![](../media/image296.png)

6.  Refine the parallax removal (at ground level) by moving Right
    image only. In other words, put the dot on the ground.

7.  Press `Sample` on the IPM window to collect the point measurement.

    ![](../media/image297.png)

8.  Press `Save` on the IPM window to write the measurement to disk.
    Then press `Close`.

    ![](../media/image298.png)

9.  Select `File > Exit` on the Automated Triangulation window.

    ![](../media/image299.png)

10. **GO TO 19.6.1 \*\*Restore Original (A-Priori) Support Files,
    and reiterate.**

### \*\*Select Different Horizontal Control Point

1.  Close the Move To Point window (but keep the Coordinate Measurement
    tool running.)

    ![](../media/image300.png)

2.  Roam the stereo model and visually correlate a distinguishable trend
    in one of the MOLA tracks (e.g., the tracks going over mound), with
    a distinguishable feature in the stereo model (e.g., a mound).
    Zoom-In and Zoom-Out during the search for these features.

3.  In the identified trend, choose a single MOLA track point to “tie”
    to a distinguishable correlated feature in the stereo model.

4.  Press the `On-Line` icon on the Feature Extraction window. This will
    give control of the extraction cursor back to the Feature
    Extraction Tool.

    ![](../media/image301.png)

    Note: Interactive Point Measurement (IPM) takes automatic control of
    the extraction cursor and IPM cannot be running when we use the
    Feature Extraction tool. If IPM is running, you must exit it before
    returning to the Feature Extraction tool. There is no conflict if
    the main Automated Triangulation window remains open.

5.  Move the extraction cursor close to the MOLA Track point of interest
    (i.e., one that is correlated with a feature in the stereo model.)
    Zoom to 1:1 and refine the placement of the extraction cursor
    if needed.

    ![](../media/image302.png)

6.  Press the Left Mouse button on the TopoMouse to select the
    track point.

    ![](../media/image303.png)

    The extraction cursor will jump to the MOLA Track point, and the
    selected track point will be displayed as white.

    ![](../media/image304.png)

7.  **DO NOT MOVE THE TOPOMOUSE**. (If you think you moved it, re-select
    the track point before proceeding.) On the Coordinate Measurement
    window, select Capture Point. This will record the longitude,
    latitude and elevation of the selected MOLA track point in the
    report section of the Coordinate Measurement window.

    ![](../media/image305.png)

8.  On the Coordinate Measurement Tool window, select `Options >
    Move To Point`.

    ![](../media/image306.png)

    The Move To Point window will appear, populated with the coordinates
    of the MOLA Track point.

    ![](../media/image307.png)

9.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](../media/image308.png)

10. Use the Scroll Bar to the right of the point list, and scroll to the
    bottom of the list. Click on the Point ID of the XYZ Control point
    to select it. (IPM will move the stereo display to the
    measured point.)

    ![](../media/image309.png)

11. From the Move To Point window, copy the Longitude, Latitude and
    Elevation coordinates, and Paste them into the Coordinates fields
    for the XYZ point. Make sure not to leave behind any negative signs.
    (Alternatively, you can copy the captured coordinates listed in the
    Coordinate Measurement window.)

    ![](../media/image310.png)

12. Un-check the boxes in the `Measured` field for both images. (This
    will also unlock both images so that point can be measure at
    another location.)

    ![](../media/image311.png)

13. On the Move To Point window, press `Move To Point`. This will move
    the extraction cursor to the location of the selected MOLA
    Track point. (The selected track point will still be colored white.)

    ![](../media/image312.png)

14. Place the extraction cursor on the feature in the stereo model you
    want to correlate with the selected track point. (Make sure the
    extraction cursor is also on the ground.)

15. In the IPM window, lock the Left image by checking its Lock box.

    ![](../media/image313.png)

16. Refine the parallax removal (at ground level) by moving Right
    image only. In other words, put the dot on the ground.

17. Press `Sample` on the IPM window to collect the point measurement.

    ![](../media/image314.png)

18. Press `Save` on the IPM window to write the measurement to disk.
    Then press “Close”.

    ![](../media/image315.png)

19. Select `File > Exit` on the Automated Triangulation window.

    ![](../media/image316.png)


20. **GO TO 19.6.1 \*\*Restore Original (A-Priori) Support Files,
    and reiterate.**

## Update Vertical (Z) Control

Because we have shifted the stereo model horizontally, we must correct
the elevation estimates of the Z Control points.

1.  From the SOCET SET menu bar, select `USGS Tools > Add
    Vertical Control`.

    ![](../media/image317.png)

2.  If the project file listed in the Project File field is correct,
    check the box next to the Project File field to confirm it.
    Otherwise, press the `Project File…` button to bring up the list of
    project files, and select `<ProjectName>.prj` from the list.

    ![](../media/image318.png)

3.  Press `ATF File…`. (We must select the current ATF file.)

	![](../media/image319.png)

4.  In the Open window, select `<ProjectName>_Abs_XYZ_Ctrl`, and then press `Open`.

	![](../media/image320.png)

5.  The input Grid File should be `<ProjectName>_mola.asc` located
    in the `MOLA_DEM` folder. Either confirm the “Grid File” listed is
    correct by checking its check box, or press the `Grid File…`
    button to
    select `D:\\DATA\\<ProjectName>\\MOLA_DEM\\<ProjectName>_mola.asc`.

	![](../media/image321.png)

6.  The input Track File should be `<ProjectName>.tab` located in
    the `MOLA_TRACKS` folder. Either confirm the `Track File` listed is
    correct by checking its check box, or press the `Track File…` button
    to
    select `D:\\DATA\\<ProjectName>\\MOLA_TRACKS\\<ProjectName>.tab`.

    ![](../media/image322.png)

7.  Press `Execute`. (If the Execute button is not activated please
    check the confirmation checkboxes.)

    ![](../media/image323.png)

8.  Close the GUI via the close icon.

    ![](../media/image324.png)

## Restore Original (A-priori) Support Files


1.  Open Windows Explorer. Navigate to
    `D:\\DATA\\<ProjectName>\\<ProjectName_Original`, select all
    the files in the folder, and Copy them.

    ![](../media/image325.png)

2.  Move up one folder so you are now in `D:\\DATA\\<ProjectName>`,
    and paste the files.

    ![](../media/image326.png)

3.  In the pop-up window, check the box in the lower left corner to “do
    this for the next 3 conflicts”, then select `Copy and Replace`.

    ![](../media/image327.png)

4.  Close the Windows Explorer window.

## Final Bundle Adjustment


1.  From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](../media/image328.png)

2.  In the Automated Triangulation window, press `Solve`.

    ![](../media/image329.png)

3.  Press `Yes` on the pop-up to overwrite back up files.

    ![](../media/image330.png)

4.  Press `Start` in the `Simultaneous Solve` window.

    ![](../media/image331.png)

5.  Once the adjustment is completed, evaluate the errors in
    the adjustment.

    **An acceptable solution has (1) an Image (pixels) RMS of \~0.6 or
    less, and (2)** **no individual point measurement has an error
    greater than 2 pixels**.

    Press `Results` button in the Simultaneous Solve window to review
    error of individual point measurements

    ![](../media/image332.png)

6.  Points in the Residuals window are grouped by Type, and
    automatically sorted from highest to lowest residual within each
    Type category. The Line and Sample fields list the point measurement
    errors in pixels. In the Absolute Orientation procedure, there is a
    mix of Z-Control and XYZ-Control points, so scroll through the list
    to each section looking for unacceptable point measurement errors.

    ![](../media/image333.png)

    ![](../media/image334.png)

7.  **If points have pixel errors greater than 2.0 pixels, GO TO: 19.10
    Point Weights Refinement. Otherwise, continue to next step.**

8.  If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, then Press `Close` on the
    Multi-Sensor Triangulation Residuals window.

    ![](../media/image335.png)

9.  Press `Save` on the Simultaneous Solve window.

    ![](../media/image336.png)

10. Press `Yes` on the Done pop-up window.

    ![](../media/image337.png)

11. Press `Close` on the Simultaneous Solve window.

    ![](../media/image338.png)

12. Select `File > Exit` on the Automatic Triangulation window.

    ![](../media/image339.png)

    Absolute Orientation is now complete!

13. **SKIP: 19.10 Point Weights Refinement *and* 19.11 Point
    Re-Measurement Process, GO TO: 19.12 Re-Load Images.**

## Point Weights Refinement

*Continuing from 19.9 Final Bundle Adjustment…*

We have now updated the elevation estimates to the Z-Control points. If
the Image RMS < \~0.6 pixels; and Point Errors < 2.0 pixels
criteria has not been met, the cause may be that the weights (i.e.,
Accuracy Values) assigned to the elevation estimates by “Add Vertical
Control” are too stringent. We will first evaluate and adjust Accuracy
values. If the criteria of an acceptable solution is still not met after
another bundle adjustment (Solve), then we will re-measure points.

1.  From the `Multi-Sensor Triangulation Residuals` window, record (on a
    piece of paper) the Point ID’s of the points with > 2.0
    line/sample errors. Then close the Residuals window.

    ![](../media/image340.png)

2.  Press `Close` on the Simultaneous Solve window. (Do not
    press `Save`.)

    ![](../media/image341.png)

3.  Press `No` to Saving Files in the Done pop-up window.

    ![](../media/image342.png)

4.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](../media/image343.png)

5.  For each point recorded on your list:

    a.  Use the Scroll Bar to the right of the point list, and scroll to
        the point. Click on the point’s Point ID to select it.

       ![](../media/image344.png)

    b.  IPM will move the stereo display to the point. Look at the
        measurement in stereo. If the point is on a slope, the
        Weight/Accuracy assigned to the Z coordinate may be too tight.
        We suggest you **increase the accuracy by approximately a factor
        of 2: double click in the Accuracy field for Z, delete the old
        value and type in the new value, then press the enter key.**

       ![](../media/image345.png)

6.  When you are done updating Accuracy values, press `Save` then
    `Close` on the IPM window.

    ![](../media/image346.png)

7.  Press `Solve` on the Automated Triangulation window.

    ![](../media/image347.png)

8.  Press `Start` on the Simultaneous Solve window.

    ![](../media/image348.png)

9.  Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](../media/image349.png)

10. **If the solution continues to have points with larger than 2 pixel
    errors, the problem may be a bad measurement(s), so GO TO 19.11
    Point Re-Measurement Process. Otherwise, continue to next step.**

11. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, we will exit Multi-Sensor
    Triangulation, and re-enter it in order to refresh the values stored
    in computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](../media/image350.png)

12. Press `Close` on the Simultaneous Solve window. (Do Not
    Press `Save`.)

    ![](../media/image351.png)

13. Press `No` to Saving Files in the Done pop-up window.

    ![](../media/image352.png)

14. Select `File > Exit` on the Automatic Triangulation window.

    ![](../media/image353.png)

15. Re-enter MST: From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](../media/imag354.png)

16. Press `Solve` on the Automatic Triangulation window.

    ![](../media/image355.png)

17. Press `Yes` on the pop-up to overwrite back up files.

    ![](../media/image356.png)

18. Press `Start` on the Simultaneous Solve window.

    ![](../media/image357.png)

19. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](../media/image358.png)

20. Press `Yes` on the Done pop-up window.

    ![](../media/image359.png)

21. Press `Close` on the Simultaneous Solve window.

    ![](../media/image360.png)

22. Select `File > Exit` on the Automatic Triangulation window.

    ![](../media/image361.png)

    Absolute Orientation is now complete!

23. **SKIP: 19.11 Point Re-Measurement Process, GO TO: 19.12
    Re-Load Images.**

## Point Re-Measurement Process

*Continuing from 19.10 Point Weights Refinement…*

1.  On the `Multi-Sensor Triangulation Residuals` window, Left-Click on
    the Point ID(s) of the points to re-measure. (Hold the Control Key
    down to select multiple points.) Then press `Re-measure Point(s)…`.
    The re-measure point window will now open with the points selected.

    ![](../media/image362.png)

2.  Left-Click on the point to re-measure. The View 1 (stereo display)
    window will display the current point measurement.

    ![](../media/image363.png)

3.  Un-check the Measured box for the Right image only, to
    remove parallax.

	> NOTE: Relocating the point is not advised because an elevation estimate is associated with the point.

	![](../media/image364.png)

4.  Clear the parallax by moving the Right image only (i.e., put the dot
    on the ground).

5.  Press `Sample` to collect the point measurement.

    ![](../media/image365.png)

6.  Press `Save` to write the measurement to disk.

    ![](../media/image366.png)

7.  Repeat re-measurement process for remaining points in the list. (Go
    back to step 2.)

8.  Press `Close` after all points in the list are re-measured.

    ![](../media/image367.png)

9.  Press `Close` on the Multi-Sensor Triangulation Residuals window.

    ![](../media/image368.png)

10. Press `Start` on the Simultaneous Solve window.

    ![](../media/image369.png)

11. Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](../media/image370.png)

12. If there are points with larger than 2 pixel errors, repeat the
    19.11 Point Re-Measurement Process from step 1.

13. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, we will exit Multi-Sensor
    Triangulation, and re-enter it in order to refresh the values stored
    in computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](../media/image371.png)

14. Press `Close` on the Simultaneous Solve window. (Do not
    press `Save`.)

    ![](../media/image372.png)

15. Press `No` to Saving Files in the Done pop-up window.

    ![](../media/image373.png)

16. Select `File > Exit` on the Automatic Triangulation window.

    ![](../media/image374.png)

17. Re-enter MST: From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](../media/image375.png)

18. Press `Solve` on the Automatic Triangulation window.

    ![](../media/image376.png)

19. Press `Yes` on the pop-up to overwrite back up files.

    ![](../media/image377.png)

20. Press `Start` on the Simultaneous Solve window.

    ![](../media/image378.png)

21. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](../media/image379.png)

22. Press `Yes` on the Done pop-up window.

    ![](../media/image380.png)

23. Press `Close` on the Simultaneous Solve window.

    ![](../media/image381.png)

24. Select `File > Exit` on the Automatic Triangulation window.

    ![](../media/image382.png)

    Absolute Orientation is now complete!

## Re-Load Images
 
After the Absolute Orientation is complete, it is necessary to re-Load the images in order to view them with the results of the adjustment.

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](../media/image383.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](../media/image384.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](../media/image385.png)

4.  Press `Load`.

	![](../media/image386.png)

5.  Press `Close`.

	![](../media/image387.png)

## Backup Absolute Orientation Results

1.  From the SOCET SET menu bar, select `USGS Tools >
    Backup Orientation`.

    ![](../media/image388.png)

2.  **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press “OK”.** (Otherwise the backup will be made in, and for, the
    wrong project!)

    ![](../media/image389.png)

3.  Replace `Backup_0` with `Absolute_XYZ_Control` in the Local
    folder name field. The backup folder will be
    named `<ProjectName>_Absolute_XYZ_Control`.

    ![](../media/image390.png)

4.  Press `Backup`.

    ![](../media/image391.png)