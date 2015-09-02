# Import MOLA ArcGrid DTM

 1. From
    the SOCET SET menu bar, select `Preparation > Import > Terrain > ArcGrid`.
    ![](media/image55.png)
2. Press the button next to the `Input ASCII ARC GRID File` field to bring up a file selection window.
    ![](media/image56.png)
3. Navigate to `D:\\DATA\\<ProjectName>\\MOLA_DEM`. Select `<ProjectName>_mola.asc`, and press `Open`.
    ![](media/image57.png)
4. Enter output DTM File name.

    > The easiest way is to copy/paste the input name without the .asc extension.
    
    > Then press the return key and SOCET SET will automatically add the path and dth extension.
    ![](media/image58.png)
5. Set the Cell size Format to Decimal Degrees. Right-Click on down arrow to display drop-down box of options and select Decimal Degrees.
    ![](media/image59.png)
6. Press `Start` to import the MOLA ARC Grid.
    ![](media/image60.png)
7. Select `File > Exit` when import is finished.
    ![](media/image61.png)

## Verify MOLA DTM Import

Display the MOLA DTM as contours using Interactive Terrain Edit (ITE) to verify the import.

1. From the SOCET SET menu bar, select `Extraction > Terrain > Interactive Edit`.
    ![](media/image62.png)
2.  Select `File > `Open DTM…` on the ITE window.
    ![](media/image63.png)
3.  Select `<ProjectName>_mola` and press `OK`.
    ![](media/image64.png)
4.  Press the `Setup DTM Graphics` icon on the ITE window.
    ![](media/image65.png)
5.  On the Preferences window, Left-Click on down arrow next to the Mode field to display drop-down box of options, and select
    Editable Contours.
    ![](media/image66.png)
6. Set the Contour Interval field to 50.0, and press `OK`.
    ![](media/image67.png)
7.  Press the `Draw Terrain Graphics` icon on the ITE window. The MOLA contours will be drawn on the View 1 (stereo display).
    ![](media/image68.png)
8.  When the MOLA Grid import is verified, select `File > Exit` on the ITE window.
    ![](media/image69.png)