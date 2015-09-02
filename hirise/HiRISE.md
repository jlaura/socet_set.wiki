<a name="hirise"></a>
1\.  [Disclaimers](#disclaimers)  
2\.  [Guest Facility Log On Procedure](#guestfacilitylogonprocedure)  
2.1\.  [SOCET SET (Windows) Workstation](#socetsetwindowsworkstation)  
2.2\.  [ISIS (UNIX) Processing Machine: astrovm-guest](#isisunixprocessingmachine:astrovm-guest)  
3\.  [ISIS Machine and SOCET SET Workstation Interface for Guest Accounts](#isismachineandsocetsetworkstationinterfaceforguestaccounts)  
4\.  [ISIS Pre-Processing Overview](#isispre-processingoverview)  
4.1\.  [Create a working directory](#createaworkingdirectory)  
4.2\.  [Create image subdirectories](#createimagesubdirectories)  
4.3\.  [Download the images](#downloadtheimages)  
4.4\.  [Image Quality Evaluation](#imagequalityevaluation)  
4.5\.  [High Frequency Jitter Evaluation](#highfrequencyjitterevaluation)  
4.6\.  [Create image import list](#createimageimportlist)  
4.7\.  [Process images for import](#processimagesforimport)  
4.8\.  [Collect stereo statistics, MOLA DTM and MOLA track points](#collectstereostatisticsmoladtmandmolatrackpoints)  
5\.  [SOCET SET Workstation Setup](#socetsetworkstationsetup)  
5.1\.  [SOCET SET root paths](#socetsetrootpaths)  
5.2\.  [Planer Stereo Display Calibration](#planerstereodisplaycalibration)  
5.3\.  [Starting SOCET SET](#startingsocetset)  
5.4\.  [Status Message Window](#statusmessagewindow)  
6\.  [Create a SOCET SET Project](#createasocetsetproject)  
6.1\.  [Launch the Project Editor](#launchtheprojecteditor)  
6.2\.  [Create a new project](#createanewproject)  
6.3\.  [Set the Datum](#setthedatum)  
6.4\.  [Set the Coordinate System](#setthecoordinatesystem)  
6.5\.  [Select a vertical reference](#selectaverticalreference)  
6.6\.  [Define the location of the images folder/directory](#definethelocationoftheimagesfolder/directory)  
6.7\.  [Create the Project Files and Folders](#createtheprojectfilesandfolders)  
7\.  [Load Project](#loadproject)  
8\.  [Transfer Files to SOCET SET Workstation](#transferfilestosocetsetworkstation)  
8.1\.  [File Transfer for Guest Facility Users](#filetransferforguestfacilityusers)  
8.1.1\.  [Create ISIS subfolder under E:\\IMAGES\\<ProjectName>](#createisissubfolderundere:\\images\\<projectname>)  
8.1.2\.  [Transfer Images and Keywords files into `E:\\IMAGES\\<ProjectName>\\ISIS`](#transferimagesandkeywordsfilesinto`e:\\images\\<projectname>\\isis`)  
8.1.3\.  [Transfer MOLA Data](#transfermoladata)  
9\.  [Import Pushbroom/Linescanner Images](#importpushbroom/linescannerimages)  
10\.  [Load Images](#loadimages)  
11\.  [Establish Stereo Display Settings](#establishstereodisplaysettings)  
11.1\.  [View 1 Window Settings](#view1windowsettings)  
11.2\.  [Tracking Sensitivity](#trackingsensitivity)  
12\.  [Import MOLA ArcGrid DTM](#importmolaarcgriddtm)  
12.1\.  [Verify MOLA DTM Import](#verifymoladtmimport)  
13\.  [Import MOLA TRACKS Shapefile](#importmolatracksshapefile)  
13.1\.  [Verify MOLA Track Import](#verifymolatrackimport)  
14\.  [Backup Original Image Support Files](#backuporiginalimagesupportfiles)  
15\.  [Setup of Extraction Cursor For Beginners](#setupofextractioncursorforbeginners)  
16\.  [Determine Nadir-Most Image for Image Control](#determinenadir-mostimageforimagecontrol)  
17\.  [Image Control Overview and Naming Convention](#imagecontroloverviewandnamingconvention)  
18\.  [Image Control Stage 1: Relative Orientation](#imagecontrolstage1:relativeorientation)  
18.1\.  [Multi-Sensor Triangulation Setup](#multi-sensortriangulationsetup)  
18.2\.  [Tie Point Distribution](#tiepointdistribution)  
18.3\.  [Interactive Point Measurement Setup](#interactivepointmeasurementsetup)  
18.4\.  [Manual Tie Point Measurement](#manualtiepointmeasurement)  
18.5\.  [Bundle Adjustment](#bundleadjustment)  
18.6\.  [Point Re-Measurement Process](#pointre-measurementprocess)  
18.7\.  [Re-Load Images](#re-loadimages)  
18.8\.  [Backup Relative Orientation Results](#backuprelativeorientationresults)  
19\.  [Image Control Stage 2: Vertical Adjustment to MOLA](#imagecontrolstage2:verticaladjustmenttomola)  
20\.  [Image Control Stage 3: Absolute Orientation](#imagecontrolstage3:absoluteorientation)  
21\.  [Epipolar (Pair-Wise) Rectify Controlled Images](#epipolarpair-wiserectifycontrolledimages)  
22\.  [Generate DTM](#generatedtm)  
23\.  [Edit DTM](#editdtm)  
24\.  [Generate Orthorectified Images](#generateorthorectifiedimages)  
25\.  [Export DTMs and Orthoimages](#exportdtmsandorthoimages)  
26\.  [Conversion of ISIS3 Cube to ARC Compatible Formats](#conversionofisis3cubetoarccompatibleformats)  
<a name="disclaimers"></a>

# 1\. Disclaimers
***Trademarks and Tradenames***

Any use of trade, product, or firm names in this document is for
descriptive purposes only and does not imply endorsement by the U.S.
Government.

***ISIS Warranty***

Although has been used by the USGS, no warranty, expressed or implied,
is made by the USGS as to the accuracy and functioning of such software
and related material nor shall the fact of distribution constitute any
such warranty, and no responsibility is assumed by the USGS in
connection therewith.

***Preliminary Content***

Please note that some information provided in this document may be
preliminary in nature. This information is provided with the
understanding that it is not guaranteed to be complete, and conclusions
drawn from such information are the responsibility of the user.<a name="guestfacilitylogonprocedure"></a>

#2\. Guest Facility Log On Procedure

<a name="socetsetwindowsworkstation"></a>

## 2.1\. SOCET SET (Windows) Workstation

1.  Press and hold the keys Ctrl Alt Del. A login screen will appear.
2.  *Enter your Username*: .\\dpw-user**\#**

	Where **\#** is the last two digits of the igswzawg… number on each machine. See the ID label on the top of the Planar monitor associated with your workstation.
	
3.   *Enter your Password*: We will provide you the password. You will
    use the same password for Windows and UNIX login.


<a name="isisunixprocessingmachine:astrovm-guest"></a>

## 2.2\. ISIS (UNIX) Processing Machine: astrovm-guest

1.  Open a PuTTY Session from the Windows Start Menu.

2.  When the PuTTY Configuration window opens, select astrovm-guest
    under “Saved Sessions” to select it. Next, press “Open”. Enter the
    password when prompted. The password is the same for Windows and
    UNIX Guest Facility accounts.

    Note that dpw-user\#@astrovm-guest under “Host Name” will reflect
    the same two digits as at the end of the igswzawg…number on
    each machine.
    
![](./media/image2.png)
<a name="isismachineandsocetsetworkstationinterfaceforguestaccounts"></a>

#3\. ISIS Machine and SOCET SET Workstation Interface for Guest Accounts


To transfer files between our ISIS processing machines and SOCET SET
workstations, we use shared network drives. For our columnGuest Facility
Users and participants of our training workshops, the shared network
drive is named Z: on the SOCET SET Workstations. On ISIS machine
astrovm-guest, this drive is accessed under /local\_work.

Each Guest Facility account has access to localized folders and
directories on the shared network drive based on the SOCET SET machine
in use (these folders/directories are not accessible between SOCET SET
workstations). When a Guest Facility user logs onto a SOCET SET machine
or astrovm-guest, they will be *automatically* set to the root directory
they have access to on the shared drive.

A SOCET SET project is divided into two folders: one to store data, the
second to store images. The location of these folders is site dependent.
At USGS Astrogeology, the project’s data folder is stored under D:/DATA
and the project’s images folder is stored under E:/IMAGES. For any given
project, SOCET SET will expect to find all data for the project in a
folder path defined by D:\\DATA\\&lt;ProjectName&gt;, and all images in
a folder path of E:\\IMAGES\\&lt;ProjectName&gt;.

Files will be transferred between the local
D:\\DATA\\&lt;ProjectName&gt; and E:\\IMAGES\\&lt;ProjectName&gt;
folders on the SOCET SET workstations, and the folders on the shared
network drive Z:.

![](media/image3.png)<a name="isispre-processingoverview"></a>

#4\. ISIS Pre-Processing Overview
In this section, we describe step-by-step procedures that are executed within ISIS as outlined in the Primer. This ISIS section focuses on ingestion of planetary image data and supporting geometric information  for transfer to SOCET SET.

*Note: Until ISIS has the calibration and “balancing” software to produce balanced cubes from PDS images, our procedure starts with the balanced cubes produced by the HiRISE Team. Note that balanced cubes are only available to HiRISE Team members.*

**For Guest Facility Users only.** We will download the balanced cubes for your project before your arrival. Please contact us at [PlanetaryPhotogrammetry@usgs.gov](mailto:PlanetaryPhotogrammetry@usgs.gov) with the HiRISE stereo pairs you plan to process well in advance of your scheduled arrival date.

<a name="createaworkingdirectory"></a>

## 4.1\. Create a working directory

Create a working directory on your ISIS machine for image processing.
It is recommended that the working directory be named to represent the
project/area you are working on. We will refer to the working
directory as &lt;ProjectName&gt; from this point on in this tutorial.
The UNIX command to create the directory is:

`mkdir <ProjectName>`

*Note: The &lt; and &gt; characters surrounding ProjectName is syntax for a variable name and not part of the command.*

<a name="createimagesubdirectories"></a>

## 4.2\. Create image subdirectories

Under &lt;ProjectName&gt;, create separate directories for each imageto process (&lt;imgdir&gt;). We suggest that &lt;imgdir&gt; be the
image name, e.g., PSP\_001714\_1415. UNIX commands are:

```
> cd <ProjectName>
> mkdir <imgdir1>
> mkdir <imgdir2>
```

<a name="downloadtheimages"></a>

## 4.3\. Download the images

*NOTE: This requires special permission and an account on PIRL.*

Download the RED balanced cubes (\*RED\*.balance.cub) into each &lt; ProjectName&gt;/&lt;imgdir&gt; directory, as in the following examples.

`> cd <ProjectName><imgdir>`

1.  rsync balanced cubes as follows:
`> rsync -rltvz hisync.lpl.arizona.edu::hirise_data/HiStitch/ESP/<ORB_dir>/<ESP_dir>/\*RED*\.cub`
2.  rysnc color cubes as follows:
`rsync -rltvz hisync.lpl.arizona.edu::hirise_data/HiColorNorm/ESP/<ORB_dir>/<ESP\_dir>/\*COLOR*\.cub`

<a name="imagequalityevaluation"></a>

## 4.4\. Image Quality Evaluation

Use the ISIS program *qview* to display the cubes before processing, and examine their quality. This step is intended to make sure the images do not have any signal-to-noise/haze problems (see Figure 1) that will make them undesirable for automatic DEM extraction. Steps are:

1. Activate the graphics viewing utility for the UNIX environment. For
    the Guest Facility accounts, activate the Xming utility from the
    tool bar.

2.  Initiate the current ISIS release as follows:
	
	`> setisis isis3`

3.  Then enter the qview command as follows:

	`> qview <image_id>.balance.cub`

![](media/image8.png)
*Figure 1. Examples of noise and haze that may cause matcher problems*	

<a name="highfrequencyjitterevaluation"></a>

## 4.5\. High Frequency Jitter Evaluation

*Until correcting for spacecraft jitter is part of the HiRISE processing pipeline at U of A*, check for extreme spacecraft jitter before continuing on, by running ISIS program *hijitreg* on the RED4 and RED5 CCDs as follows:

```
> setisis isis3
> hijitreg from=<RED4_balanced_cub> match=<RED5_balanced_cub> flatfile=<output\_flat\_file>
```

Once we have the flatfile in place, the following steps can be executed
to check for jitter:

-   *Bring &lt;output\_flat\_file&gt; into MS EXCEL*

-   *Calculate the difference of RegLine-FromLine*

-   *Make a plot of the differences. *

The relative oscillation of the RegLine-FromLine difference gives an indication of the jitter in pixels, as shown in Figure 2.

![](media/image9.png)
*Figure 2. hijitreg flat file imported into excel, and Regline
-Fromline calculated (see the red field)*

Evaluate the relative magnitude of the plot– not the absolute value of RegLine-FromLine, to determine the amount of jitter. Jitter that is less than 2 pixels is very workable, as in the example shown in Figure 3.

![](media/image10.png)
*Figure 3. Example plot of acceptable jitter.*

If the overall jitter is between 2 - 3 pixels, you *may* have problems. At 4 pixels, you will *definitely* have problems.

If the jitter and image quality are acceptable, create a listing of *RED*.balance.cub files in &lt;ProjectName&gt;/&lt;imgdir&gt; and then run hi4socet.pl (details below). hi4socet.pl performs ISIS3  processing on HiRISE RED CCDs to generate a \*.raw and a \*\_keywords.lis file for transfer to your SOCET SET workstation. Specifically, hi4socet.pl:

1. creates a 32-bit noproj'ed mosaic of the CCDs
2. converts the 32-bit mosaic to 8-bit and reports the stretch pairs used for the conversion to \*\_STRETCH\_PAIRS.lis
3. converts the 8-bit image to a raw file (\*.raw)
4. creates a list file of the SOCET SET USGSAstroLineScanner sensor model's keywords and values (\*\_keywords.lis)

*Tip: Please try to organize your time as running hi4socet.pl may take hours to run.*

<a name="createimageimportlist"></a>

## 4.6\. Create image import list

hi4socet.pl requires the image cub list as input. Commands to generate this list are:

```
> cd <ProjectName>/<imgdir>
> ls \*.cub > cube_list
```

<a name="processimagesforimport"></a>

## 4.7\. Process images for import

Commands to run hi4socet.pl are:

```
> setisis isis3
> hi4socet.pl cube\_list
```

<a name="collectstereostatisticsmoladtmandmolatrackpoints"></a>

## 4.8\. Collect stereo statistics, MOLA DTM and MOLA track points

For HiRISE stereo processing in SOCET SET, we work in the Geographic
Coordinate system. For input parameters to a project in geographic
coordinates, you will need a planetographic latitude and positive east
longitude reference point, and an estimated elevation range expected in
the map area. Additionally, to control a stereo pair to MOLA, you will
need the portion of the MOLA gridded data and MOLA Track data that cover
the project area. These datasets must also be in the planetoographic
latitude and positive East longitude system.

Based on the stereo coverage on a HiRISE (or MRO CTX) stereo pair, PERL
script *hidata4socet.pl* will run ISIS3 and PEDR programs to generate
the needed MOLA DEM and MOLA track files, along with a statistics files
needed for the creation of &lt;ProjectName&gt; in SOCET SET. Simply run
*hidata4socet.pl* within working directory &lt;ProjectName&gt; as
follows:

```
> cd <ProjectName>
>hidata4socet.pl <ProjectName> <imgdir1>/<noproj_img1> <imgdir2>/<noproj_img2>
```

Where: 

* ProjectName = Name of the SOCET SET project
* &lt;imgdir1&gt;/&lt;noproj\_img1&gt; = First noproj'ed image of a stereo pair
* &lt;imgdir2&gt;/&lt;noproj\_img2&gt; = Second noproj'ed image of a stereo pair

The output products of hidata4socetl.pl are as follows:

1. A MOLA DEM as an ISIS3 cube and an ascii ARC Grid. The MOLA DEM will
be stored in &lt;ProjectName&gt;/MOLA\_DEM and named
&lt;ProjectName&gt;\_mola.cub and &lt;ProjectName&gt;\_mola.asc.

2. The MOLA track data as a Shapefile and a table file. The track data
will be stored in &lt;ProjectName&gt;/MOLA\_TRACKS. Shapefile will be
named &lt;ProjectName&gt;Z.shp. The table file will be named
&lt;ProjectName&gt;.tab. (Other miscellaneous files will also be stored
in &lt;ProjectName&gt;/MOLA\_TRACKS, but are not directly used in the
stereo processing.)

3. A file listing the geographic reference point coordinate and
elevation range of the stereo-overlap area. This file will be named
&lt;ProjectName&gt;\_SS\_statistics.lis, and located in
&lt;ProjectName&gt;.<a name="socetsetworkstationsetup"></a>

#5\. SOCET SET Workstation Setup

<a name="socetsetrootpaths"></a>

## 5.1\. SOCET SET root paths

There are three primary paths defined in the SOCET SET defaultconfiguration. These paths are site dependent, and are:

* &lt;install\_path&gt; = The path for executables and system level support files in the SOCET SET application suite. At the Astrogeology Guest Facility, this path is C:\\SOCET\_SET\_5.6.0.

* &lt;data\_path&gt; = The default root path to the various project folders and project files (\*.prj). At the Astrogeology Guest Facility, this path is D:\\DATA.

* &lt;image\_path&gt; = The default root path to imagery for various project folders. At the Astrogeology Guest Facility, this path is E:\\IMAGE.

In the case of a project named &lt;ProjectName&gt;, SOCET SET will expect to find all images in a folder path of &lt;image\_path&gt;\\&lt;ProjectName&gt; (e.g., E:\\IMAGES\\&lt;ProjectName&gt;), and all data for the project in a folder path defined by &lt;data\_path&gt;\\&lt;ProjectName&gt; (e.g., D:\\DATA\\&lt;ProjectName&gt;).

<a name="planerstereodisplaycalibration"></a>

## 5.2\. Planer Stereo Display Calibration

In order to see 3D (stereo) correctly, it is important to have the two
screens meet the beam splitter display device at sympathetic angles;
this is accomplished by adjusting the beam splitter set screws to change
the orientation of the beam splitter relative to the two display
monitors. If the display appears “de-focused” it is necessary to make
these adjustments before the measurement process is begun, in order to
reduce the eye strain associated with the stereo viewing process.
![](media/image11.png)
<a name="startingsocetset"></a>

## 5.3\. Starting SOCET SET

The very first step is to locate the following icon on the Windows
Desktop. Double click on this icon to start SOCET SET, and wait until
all components are activated.

![](media/image12.png)

<a name="statusmessagewindow"></a>

## 5.4\. Status Message Window

The Status Message Window should come up automatically (usually in the
lower left corner of the console monitor.) This window captures status
messages and error messages issued by SOCET SET, and is helpful to have
open at all times.

![](media/image13.png)

If the Status Message window did not come up, do the following:

From the SOCET SET menu bar, select `Tools > Status Message`.

![](media/image14.png)
<a name="createasocetsetproject"></a>

# 6\. Create a SOCET SET Project

For HiRISE stereo processing, create a project in Geographic Coordinates, using Mars2000 as the datum. (Note that SOCET SET also allows a project in a map projection. This would generally be needed only if the project is (a) polar and (b) spans a large range of latitudes.)

<a name="launchtheprojecteditor"></a>

## 6.1\. Launch the Project Editor

From the SOCET SET menu bar, select `“Project” > “Create/Edit Project”`.

![](media/image15.png)

<a name="createanewproject"></a>

## 6.2\. Create a new project

Select `“File” > “New”`

![](media/image16.png)

<a name="setthedatum"></a>

## 6.3\. Set the Datum

1. Press the box next to the datum field to bring up the `“Select a Datum”` window.

	![](media/image17.png)
	
2.  Right-Click on the down arrow in the selection window to display drop-down box of options.
	
	![](media/image18.png)
	
3. Scroll about 90% down the list, *or* press the letter M to skip down the list to the datums starting with the letter M. Select `Mars2000` and then press `OK`.
	
	![](media/image19.png) ![](media/image20.png)

<a name="setthecoordinatesystem"></a>

## 6.4\. Set the Coordinate System

For SOCET SET projects in Geographic Coordinates, you must enter a reference latitude and longitude coordinate (this is equivalent to the center longitude and center latitude of the equi-rectangular map projection.)

The reference latitude and longitude coordinates can be found in the SOCET SET project statistics file, generated by `hidata4socet.pl`.

 1. Use a text editor to open `<ProjectName>_SS_statistics.lis`. For columnGuest Facility Users, this file is located in `Z:\\<ProjectName>` and
    named `<ProjectName>_SS_statistics.lis`.
 	
 	![](media/image21.png)
 	
 2. On the Create/Edit Project window, Left-Click on the down arrow next to Coordinate System name to display drop-down box of options and select Geographic.
 
 	![](media/image22.png) ![](media/image23.png)
 	
 3. You will be prompted to enter a reference point within the project in Degrees Minutes Seconds (DMS) format. Enter the coordinate listed in `<ProjectName>_SS_statistics.lis` file generated by `hidata4socet.pl`. Then press `OK`.

	![](media/image24.png)
	
4. Do not close `<ProjectName>_SS_statistics.lis` yet. It is needed again, below.

5. Keep the default Lat/Lon Format definition: DD:MM:SS
	> Note: We’ve tried using a lat/lon format of decimal degrees, but found in some cases the lat/lon format is in DMS regardless. So we are sticking with DMS throughout SOCET SET processing.
	
	![](media/image25.png)

6. Keep the default Units definition: Meters

	![](media/image26.png)

<a name="selectaverticalreference"></a>

## 6.5\. Select a vertical reference

1. Press the “Ellipsoid” radio button (this should be the default).

	![](media/image27.png)
	
2. For the Min and Max Ground Elevations, enter the minimum and maximum elevations listed in the project statistics file generated by `hidata4socet.pl <ProjectName>_SS_statistics.lis`.
	> Note: A rough estimate of the expected elevation range over the project area is all that is needed.

	![](media/image28.png)
	
3. Now close `<ProjectName>_SS_statistics.lis`.

<a name="definethelocationoftheimagesfolder/directory"></a>

## 6.6\. Define the location of the images folder/directory

1. Press the box next to the Location field to bring up a selection window.

	![](media/image29.png)
	
2. Press `Edit Locations` to add a directory/folder to the File Location list.

	![](media/image30.png)
	
3. The WordPad editor will be initiated. **Scroll to the bottom of the file.** Enter your desired location/folder name following the format of the location.list file, then save and exit from WordPad.
    >Note: (1) Do not use tab in editing the File locations information
    as it will lead to errors in intrepretation by SOCET SET. **(2) We
    scroll to the bottom of the list because the top three lines define
    a default images folder, and the default should not be changed.**

	![](media/image31.png)

4. From the File Location window (it remained open while editing the location.list file), you can now scroll to the bottom of the list and select your location/folder for the project to store and create images in.
	> Note: If your folder name is not listed, press `Cancel` and reopen the file (by pressing the box next to Location field) to see your folder name.

	> Note: Upon data entry the window may report that there is “no such directory”, it is safe to ignore this prompt and continue. (The directory will be created for you once project creation is complete.)
	
	![](media/image32.png)

<a name="createtheprojectfilesandfolders"></a>

## 6.7\. Create the Project Files and Folders

1. Select `File > Save As`.

	![](media/image33.png)
	
2. Enter the name of the project in the pop-up window, then press “OK”.

	![](media/image34.png)
	
	If the images folder did not previously exist (set in the previous section), SOCET SET will now create it, along with the data folder.
	For an elevation range below -300 meters, or greater than 10000 meters, you will get a warning message. This warning can be ignored for non-Earth projects.
	
	![](media/image35.png)
	
3. Select `File > Exit`.
	
	![](media/image36.png)<a name="loadproject"></a>

#7\. Load Project

1. From the SOCET SET menu bar, select `File > Load Project`.
![](media/image36.png)
2. From the pop-up window, scroll to find your project (the list of projects is in alphabetical order), select it and press `OK`.
![](media/image37.png)<a name="transferfilestosocetsetworkstation"></a>

#8\. Transfer Files to SOCET SET Workstation

From the ISIS processing machine, we need the following files generated by the `hi4socet.pl` and `hidata4socet.pl` scripts for each image in the
ISIS pre-processing stage:

1. `<ProjectName>/<imgdir>/<noproj_img>/*.raw`: The distortion corrected images in 8-bit raw format
2. `<ProjectName>/<imgdir>/<noproj_img>/*_keywords.lis`: The associated SOCET SET USGSAstroLineScanner keywords files, and
3. `<ProjectName>/<imgdir>/<noproj_img>/campt*.prt`: The campt report associated with the image.

If your plans are to control the stereo pair to MOLA, you will also need the following files generated by the `hidata4socet.pl` script in the ISIS pre-processing stage:

1. `<ProjectName>/MOLA_DTM/*.asc`: The MOLA DTM as an ARC Grid.
2. `<ProjectName>/MOLA_TRACKS`: The entire MOLA Tracks directory which contains the files associated with the Shape file.

It is strongly recommended that the `*.raw`, `*keywords.lis` and `campt*.prt` files (items 1, 2 and 3 from the above list) be copied into a subfolder named ISIS in the project’s images folder on the SOCET SET machine (e.g., `E:\\IMAGES\\<ProjectName>\\ISIS`), and the MOLA data files (items 4 and 5, above) be copied into the project’s data folder (e.g., `D:\\DATA\\<ProjectName>`).

<a name="filetransferforguestfacilityusers"></a>

## 8.1\. File Transfer for Guest Facility Users
<a name="createisissubfolderundere:\\images\\<projectname>"></a>

### 8.1.1\. Create ISIS subfolder under E:\\IMAGES\\<ProjectName>

1. Bring up Windows Explorer and navigate to `E:\\IMAGES\\<ProjectName>`.
2. Create a folder in `E:\\IMAGES\\<ProjectName>` and name it ISIS.

![](media/image38.png)

<a name="transferimagesandkeywordsfilesinto`e:\\images\\<projectname>\\isis`"></a>

### 8.1.2\. Transfer Images and Keywords files into `E:\\IMAGES\\<ProjectName>\\ISIS`

1. Navigate into `E:\\IMAGES\\<ProjectName>\\ISIS`.
2. Open a second Windows Explorer window, and navigate into `Z:\\<ProjectName>\\<image>`.
3. Copy the `campt_<image>.prt`, `<image>.raw` and `<image>_keywords.lis` files into `E:\\<ProjectName>\\ISIS`. Repeat for all images processed
    in `Z:\\<ProjectName>`.
4. Note that there are no subfolders under `E:\\<ProjectName>\\ISIS`.

![](media/image39.png)

<a name="transfermoladata"></a>

### 8.1.3\. Transfer MOLA Data

1. Navigate into `D:\\DATA\\<ProjectName>`.
2. Open a second Windows Explorer window, and navigate into `Z:\\<ProjectName>`.
3. Copy the `MOLA_DEM` and `MOLA_TRACKS` folders from `Z:\\<ProjectName>` into `D:\\DATA\\<ProjectName>`.

![](media/image40.png)<a name="importpushbroom/linescannerimages"></a>

# 9\. Import Pushbroom/Linescanner Images

1. Select `USGS Tools > Imports > Import Pushbroom`.
![](media/image41.png)
2. From the USGS Import Pushbroom window, if the project listed is your current project confirm the Project by clicking the `Project File` checkbox. Otherwise press `Project File…` to bring up the `Project_Selection` window, select the current project, and press `OK`.
![](media/image42.png) ![](media/image43.png)
3. Press `Image Path…` and navigate to the project’s `E:\\IMAGES/<ProjectName>/ISIS` folder. Then press `OK`.
>Note: The ISIS folder MUST contain the `<image>_keyword.lis` and `<image>`.raw files.
![](media/image44.png)
4. Either select Individually the images required for the project or use the `Select All` button to import all the images in the list.
![](media/image45.png)
5. Press `Execute`, and the utility will populate then execute program `import_pushbroom` to build the required images and project support files.
> *Note: This utility expects that the image name and the keywords file
> are in agreement with each other, with “\_keyword” appended to the
> base file name. For example, An Image file named “Image\_123.raw”
> should have an associated keywords file of “Image\_123\_keyword.lis”.*
>
> *If your import fails then please verify that the naming convention is
> correct.*
6. Close the Command Prompt Window when import is complete for all images selected.<a name="loadimages"></a>

#10\. Load Images

1. From the SOCET SET menu bar, select `File > Load Images`.
![](media/image46.png)
2. Select a Left and Right Image to display in the stereo monitor by clicking on the image id in the Left and Right panels. (Selected images will be highlighted.)
![](media/image47.png)
> Note:
>
> 1\) For image display, it does not matter which image you choose for the
> left or right “eye”. SOCET SET will align the images for best stereo
> viewing regardless of the order selected, however, you will notice a 180
> degree rotation of the stereo pair depending on the order you select the
> images.
>
> 2\) The Refresh button only refreshes the list of images, it does not
> actually reload images. Press the “Refresh” button if there are newly
> created images not showing up on the list.

3. Under `View Control Panel` settings: Ensure that `View = 1` and that `Load Point` is selected.
![](media/image48.png)
4. Press `Load`.
![](media/image49.png)
5. Press `Close`
![](media/image50.png)<a name="establishstereodisplaysettings"></a>

# 11\. Establish Stereo Display Settings

<a name="view1windowsettings"></a>

## 11.1\. View 1 Window Settings

Below is an example of the settings typically used for View 1, and may vary depending on system and data uniqueness. These settings are to be established on the View 1 window (the stereo display monitor).

![](media/image51.png)

<a name="trackingsensitivity"></a>

## 11.2\. Tracking Sensitivity

Tracking sensitivity controls the movement and speed of the TopoMouse (i.e., extraction cursor.) Before proceeding, please check that the
**tracking sensitivity** is correct for the TopoMouse (details below.)

Also, if SOCET SET crashes, the tracking sensitivity values are typically lost, and the TopoMouse behaves poorly. When this happens, you
must reset the values.

1. From the SOCET SET menu bar, select `Preferences > Tracking Sensitivity`.
    ![](media/image52.png)
2. In the diagonal of the upper matrix, enter 0.1, 0.1, **-**0.1 for X, Y and Z motion, respectively, and zeros everywhere else. Then press `Close`. *Note that the Z motion is a negative value.*
    ![](media/image53.png)
3. Press `Yes` on the pop-up window to save the new values for future sessions.
    ![](media/image54.png)<a name="importmolaarcgriddtm"></a>

# 12\. Import MOLA ArcGrid DTM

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

<a name="verifymoladtmimport"></a>

## 12.1\. Verify MOLA DTM Import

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
    ![](media/image69.png)<a name="importmolatracksshapefile"></a>

# 13\. Import MOLA TRACKS Shapefile

1. From the SOCET SET menu bar, select `Preparation > Import > Features > Shapefile`.
    ![](media/image70.png)
2.  Select `File > Open Shapefiles…` in the Shapefile Import window.
    ![](media/image71.png)
3.  Navigate to `D:\\DATA\\<ProjectName>\\MOLA\_TRACKS`. Select `<ProjectName>Z.shp`, and press `Open`.
    ![](media/image72.png)
4. Enter the Output FDB name without an extension. Then press the enter
    key and SOCET SET will add the project data path and file extension.
    ![](media/image73.png)
5. Turn on radio button for `Generate New File`, and press `Start` to import the MOLA Track Points.
    ![](media/image74.png)
6.  Select `File > Exit` when import is finished.
    ![](media/image75.png)

<a name="verifymolatrackimport"></a>

## 13.1\. Verify MOLA Track Import

Display the MOLA Track points using Feature Extraction (FE) to verify
the import.

1. From the SOCET SET menu bar, select `Extraction > Feature > Feature Extraction`.
    ![](media/image76.png)
2.  Select `File` > Open FDB…` in the FE window.
    ![](media/image77.png)
3.  Select `<ProjectName>_mola_tracks`, then press `OK`.
    ![](media/image78.png)
4.  The Feature Extraction tool should have defaulted to `Auto Draw` On, and the Tracks should be drawn on View 1. If not, press the `Draw` icon to draw the Tracks.
    ![](media/image79.png)
5.  When the MOLA Track import is verified, select `File > Exit` on the FE window.
    ![](media/image80.png)<a name="backuporiginalimagesupportfiles"></a>

# 14\. Backup Original Image Support Files

Before beginning the image control procedure, store a copy of the original (a-priori) support files in a subfolder of the project’s data folder named `<ProjectName>_Original`. Throughout the control procedure, we will copy the contents of this subfolder back into the project’s data folder for a clean adjustment, or to reset the support files if an adjustment diverges.

1. From the SOCET SET menu bar, select `USGS Tools > Backup Orientation`.
    ![](media/image81.png)
2. **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press “OK”.** (Otherwise the backup will be made in, and for, the
    wrong project!)
    ![](media/image82.png)
    ![](media/image83.png)
3. Replace **Backup_0** with **_Original** in the Local folder name field.
    ![](media/image84.png)
4. Press `Backup`.
    ![](media/image85.png)<a name="setupofextractioncursorforbeginners"></a>

# 15\. Setup of Extraction Cursor For Beginners

Experienced operators will normally use a very small dot for their extraction cursor (also known as a floating mark), but this type of floating mark will usually prove to cause eye fatigue and pointing errors for novice operators. The following is a recommendation only and not crucial to stereo processing.

1. From the SOCET SET menu bar, select `Preferences > Cursor/Graticle Editor`.
    ![](media/image86.png)
2. The following window will become active.
    ![](media/image87.png)
3.  The following recommended settings will yield the cursor shown below:

```
Cursor Style 			Cross
Color 					Yellow, or a Color Highly Visible on BW image
Center Point 			On
Cursor Size 			99
Break Size 			20
Circle Radius 		1
```
![](media/image88.png)
4. Select `File > Exit` on the Cursor/Graticule Editor window.<a name="determinenadir-mostimageforimagecontrol"></a>

#16\. Determine Nadir-Most Image for Image Control

During the Relative Orientation and Vertical Adjustment to MOLA image control stages, we will hold the nadir-most image. To determine which is
the nadir most, use a text editor to open the `campt_<image>.prt` files in `E:/IMAGES/<ProjectName>/ISIS`, and make note of the image with the smallest Emission Angle.

![](media/image89.png)<a name="imagecontroloverviewandnamingconvention"></a>

#17\. Image Control Overview and Naming Convention

Controlling HiRISE images to MOLA Tracks is a three-stage approach. Stage 1 is a Relative Orientation to remove y-parallax between the images of the stereo pair which aids stereo viewing. Stage 2 is Vertical Adjustment of the stereo model to align it in height (elevation) to the MOLA surface; which aids viewing the MOLA DTM or MOLA Tracks superimposed over the stereo pair. Stage 3 is an Absolute Orientation to align the stereo model with the MOLA Tracks, if-and-only-if there are sufficient MOLA Track data to accomplish the orientation. Depending on the analyst’s desired level of accuracy, the Image Control process can stop at any of the three stages.

**We ask that all users follow the same naming convention for triangulation file names and backup folder names (listed below)**. Following the same convention allows for ease of transition with multiple users accessing a project.

Triangulation files (\*.atf) will be named as follows:

1. `<ProjectName>_Relative.at` – Relative Orientation
2. `<ProjectName>_Rel_VertCtrl.atf` – Vertical Adjustment using relative orientation image parameters and vertical (Z) control points.
3. `<ProjectName>_Abs_XYZ_Ctrl.atf` – Absolute Orientation using absolute orientation image parameters, and XYZ Control.

Project Backup Folders will be named as follows:

1. `<ProjectName>_Original` – Stores the original (a-priori) image support files.
2. `<ProjectName>_Relative` – Stores the result of the Relative Orientation
3. `<ProjectName>_Relative_VerticalControl` – Stores the result of the Vertical Adjustment
4. `<ProjectName>_ Absolute_XYZ_Control` – Stores the result of the Absolute Orientation<a name="imagecontrolstage1:relativeorientation"></a>

#18\. Image Control Stage 1: Relative Orientation


In the Relative Orientation stage we will remove the Y-parallax between the stereo images. Y-parallax is separation of the stereo images in the Y (up-and-down) direction.

<a name="multi-sensortriangulationsetup"></a>

##18.1\. Multi-Sensor Triangulation Setup
1. From the SOCET SET menu bar, select `Preparation > Multi-Sensor Triangulation`.
    ![](media/image90.png)
2. Press the box next to the `Triangulation file` field to bring up a file selection window.
    ![](media/image91.png)
3. Enter `<ProjectName>_Relative` as the name of triangulation file and press `Save`.
    ![](media/image92.png)
4. Press `Setup`.
    ![](media/image93.png)
5. In the Setup window, press `Add`.
    ![](media/image94.png)
    
    > Note that in the Setup Window, the Ground Point File: (to be created) will automatically be named after the project name.
6. In the Strip ID Sequence box, use the default value of 1, and press `OK`.
    ![](media/image95.png)
7. You will be prompted to Select Support Files. Do this by highlighting each image in the `Available` list and moving them to
    `Selected` list via the arrow buttons. Press `OK` when done.
    ![](media/image96.png)
8. The selected images are now listed in the Setup window. Select the nadir-most image, and press `Image Data…`.
    ![](media/image97.png)
9. In the Image Data window:

    a.  make sure no check boxes are checked in the Adjust field.
    
    b.  Turn on radio button `Selected Image(s) Only` in the `Apply To` section.

    c.  Press “OK”.

	> Note: 
	
	> 1) Not allowing any parameters to adjust holds this image to it’s a-priori position and pointing.

	> 2) Please ignore the values listed in the Accuracy field, as they may not be applicable to the setup in certain cases
![](media/image98.png)
10. Go back to the Setup window. Select the Support file of the other image, and press `Image Data…`.
![](media/image99.png)
11. In the Image Data window:
 
    a.  Turn on the check boxes for the parameters listed below, and enter the corresponding accuracy values. (All other parameters are off. If a parameter is checked, it will be allowed to adjust. If it is not checked, it will remain unchanged when the triangulation is run.)

    b.  Turn on radio button `Selected Image(s) Only` in the `Apply To` section.

    c.  Press `OK`.
 ![](media/image100.png)
	
	| Parameter         | Accuracy   |
	|-------------------|------------|
	| IT pos. bias      | 100 m      |
	| CT pos. bias 		| 100 m      |
	| Radial pos. bias 	| 10 m       |
	| IT vel. bias 		| 13 m/s     |
	| CT vel. bias      | 13 m/s     |
	| Radial vel. bias  | 1.3 m/s    |
	| Kappa bias        | 0.1 degree |

12. Press `OK` in the Setup window.

    ![](media/image101.png)

13. Select `File > Save Triangulation File` in the Automated Triangulation window.
    ![](media/image102.png)

<a name="tiepointdistribution"></a>

## 18.2\. Tie Point Distribution

Using Interactive Point Measurement (details below), we will measure ***two*** “tie points” per region, as distributed in 8 regions shown here, for a minimum of 16 points. This point distribution is called “Buddy Points”, and aids in highlighting poor image measurements when solving a bundle adjustment.

> NOTE: We want to convert as many of these tie-points to z-only control in the Vertical Adjustment to MOLA stage, ***so when possible avoid steep slopes areas.***
![](media/image103.png)

<a name="interactivepointmeasurementsetup"></a>

## 18.3\. Interactive Point Measurement Setup

1. Ensure that the `View 1` window in the stereo display is set for stereo mode.
2. Be seated squarely in front of the stereo display (with stereo viewing glasses).
3. Press `Interactive Point Measurement` from the Automated Triangulation window.
    ![](media/image104.png)
4. Press `Settings` in the Interactive Point Measurement (IPM) window.
    ![](media/image105.png)
5. In the Settings for IPM window, check the `Auto Img List` box, then press “Close”.
    ![](media/image106.png)
    
<a name="manualtiepointmeasurement"></a>

## 18.4\. Manual Tie Point Measurement

1. In the IPM window:

    a.  Right Click in the Point ID field.

    b.  Select “Add” in the pop-up window.

    ![](media/image107.png)

2.  On the TopoMouse, use the zoom out button (repeatedly), to view full extents of the stereo model.

    ![](media/image108.png)

3. Move cursor to first (or next) region for tie point measurement.

    ![](media/image109.png)

4.  Use TopoMouse “Zoom in” button (repeatedly) to set view to approximately 8:1 ratio.

    ![](media/image110.png)

5.  Locate an area where terrain is relatively continuous with minimal slope, and move extraction cursor to that location.

    ![](media/image111.jpeg)

6.  In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image112.png)

7. Clear parallax by moving the Right image only and place the extraction cursor on the ground. You may use the Z wheel to fine-tune the height adjustment of the extraction cursor after Y-parallax is removed.

    ![](media/image113.png)

    >Note: You need to practice the placement of the cursor on the
    ground several times, until you have clear sense of when it is above
    or below the ground. See Appendix: A-3 Placing Dot on the Ground.

8. Use the TopoMouse “Zoom In” button (repeatedly) to set view to 1:1 ratio.

    ![](media/image114.png)

9.  In the IPM window, Unlock the Left image by unchecking its Lock box.

    ![](media/image115.png)

10. Refine the extraction cursor position to a highly discernible location that is representative of surrounding terrain and free of high relief or slope. **Do not measure edges of shadows**, because shadows “move” between image scenes, and the extraction cursor will not be truly on the ground.

    ![](media/image116.jpeg)

11. In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image112.png)

12. Refine the parallax removal (at ground level) by moving the Right image only. In other words, put the dot on the ground.

    >Note: Experienced analysts with good stereo acuity to recognize
    when auto-correlation has correlated to a false positive result, may
    want to use the “Auto-Two” feature in this step. For details, see
    Appendix: A6.1 Auto Two Feature in IPM.

13. Press `Sample` on the IPM window to collect the point measurement.

    >Note: Sample stores the measurement in computer memory only.
    *After Sample is pressed, both images will be locked and measured.*

    ![](media/image117.png)

14. Press `Save` on the IPM window to write the measurement to disk.

    ![](media/image118.png)

15. Start measurement of second (buddy) point in the same region:

    a.  In the IPM window, Right Click in the Point ID field.

    b.  Select `Add` in the pop-up window.

    ![](media/image119.png)

16. Move the extraction cursor to a new location in the current field of view.

17. In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image112.png)

18. Refine the parallax removal (at ground level) by moving the Right
    image only. In other words, put the dot on the ground.

    >Note: Experienced analysts with good stereo acuity to recognize
    when auto-correlation has correlated to a false positive result, may
    want to use the “Auto-Two” feature in this step. For details, see
    Appendix: A6.1 Auto Two Feature in IPM.

19. Press `Sample` on the IPM window to measure the (buddy) point.

    ![](media/image117.png)

20. Press `Save` on the IPM window to write the measurement to disk.

    ![](media/image118.png)

21. **Go To: Step 1 of this section (17.4 Manual Tie Point Measurement),
    and repeat this procedure for each of the regions defined in 17.2
    Tie Point Distribution.**

22. After completing the measurement process for all 8 regions (16 points), press `Close` on the IPM window.

    ![](media/image120.png)

<a name="bundleadjustment"></a>

## 18.5\. Bundle Adjustment

1.  Return to the Automated Triangulation / Full Block menu in the MST,
    and activate the adjustment procedure by pressing `Solve`.

    ![](media/image121.png)

2.  The `Simultaneous Solve` window will open, along with a `Backup` pop-up window. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image122.png)

3.  In the `Simultaneous Solve` window, press `Start` to perform the bundle adjustment.

    ![](media/image123.png)

4.  Once the adjustment is completed, the `Simultaneous Solve` window will be updated with a report of: Number of ground points generated, solution redundancy, and most importantly the RMS residual error (in Image pixels).

    **An acceptable solution has (1) an Image (pixels) RMS of \~0.6 or
    less, and (2) no individual point measurement has an error greater
    than 2 pixels.**

    Press “Results” in the “Simultaneous Solve” window to review the
    error of individual point measurements.

    ![](media/image124.png)

5.  Points in the Residuals window are grouped by Type, and automatically sorted from highest to lowest residual. The Line and Sample fields list the point measurement errors in pixels. In a Relative Orientation, all points are Tie, so inspecting the top of the list will suffice.

    ![](media/image125.png)

6. **If points have pixel errors greater than 2.0 pixels, SKIP TO: 17.6 Point Re-Measurement Process. Otherwise, continue to the next step.**

7.  If the image RMS is < \~0.6 pixels, and the maximum point measurement error is < 2.0 pixels, then press “Close” on the Multi-Sensor Triangulation Residuals window.
 
    ![](media/image126.png)

8. Press `Save` on the simultaneous solve window.

    ![](media/image127.png)

9.  Press `Yes` on the Done pop-up window.

    ![](media/image128.png)

10. Press `Close` on the Simultaneous Solve window.

    ![](media/image129.png)

11. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image130.png)

    Relative Orientation is now complete!

12. **SKIP: 17.6 Point Re-Measurement Process, GO TO: 17.7
    Re-Load Images.**

<a name="pointre-measurementprocess"></a>

## 18.6\. Point Re-Measurement Process

*Continuing from 17.5 Bundle Adjustment…*

1.  On the `Multi-Sensor Triangulation Residuals` window, Left-Click on
    the Point ID(s) of the points to re-measure. (Hold the Control Key
    down to select multiple points.) Then press `Re-measure Point(s)…`.
    The re-measure point window will now open with the points selected.

    ![](media/image131.png)

2.  Left-Click on the point to re-measure. The View 1 (stereo display)
    will display the current point measurement.

    ![](media/image132.png)

3.  You have an option of relocating the point or clearing parallax:

    a.  To relocate the point, Un-check the boxes in the `Measured`
        field for both images.

    b.  To remove residual parallax, Un-check the Measured box for the
        Right image only.

	> NOTE: Un-checking a Measured box will also un-Lock the image so it is free to move using the TopoMouse.

	![](media/image133.png)

4.  If you are re-locating the point, place the extraction cursor on the
    feature in the Left image that you would like to measure. Then Lock
    the Left image by checking the box in the Lock field for the
    Left image.

    ![](media/image134.png)

5.  For either option (re-locating the point, or removing residual
    parallax), clear the parallax by moving the Right image only (i.e.,
    put the dot on the ground).

6.  Press `Sample` to collect the point measurement.

    ![](media/image135.png)

7.  Press `Save` to write the measurement to disk.

    ![](media/image136.png)

8.  Repeat re-measurement process for remaining points in the list. (Go
    back to step 2.)

9.  Press `Close` after all points in the list are re-measured.

    ![](media/image137.png)

10. Press `Close` on the Multi-Sensor Triangulation Residuals window.

    ![](media/image138.png)

11. Press `Start` on the Simultaneous Solve window.

    ![](media/image139.png)

12. Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](media/image140.png)

13. **If there are points with larger than 2 pixel errors, Go To: Step 1
    of this section (17.6 Point Re-Measurement Process) and further
    refine the measurements.**

14. If the overall RMS < \~0.6 pixels, and all points have less than
    a 2 pixel error, we will exit Multi-Sensor Triangulation, and
    re-enter it in order to refresh the values stored in
    computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](media/image138.png)

15. Press `Close` on the Simultaneous Solve window. (Do Not
    Press `Save`.)

    ![](media/image141.png)

16. Press `No` to Saving Files in the Done pop-up window.

    ![](media/image142.png)

17. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image143.png)

18. From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image90.png)


19. Press `Solve` on the Automatic Triangulation window. (The
    triangulation file, ProjectName\_Relative, should
    load automatically.)

    ![](media/image144.png)

20. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image122.png)

21. Press `Start` on the Simultaneous Solve window.

    ![](media/image145.png)

22. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](media/image146.png)

23. Press `Yes` on the Done pop-up window.

    ![](media/image128.png)

24. Press `Close` on the Simultaneous Solve window.

    ![](media/image147.png)

25. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image143.png)

    Relative Orientation is now complete!

<a name="re-loadimages"></a>

## 18.7\. Re-Load Images

After the Relative Orientation is complete, it is necessary to re-Load
the images in order to view them with the results of the adjustment. You
should now have a parallax-free stereo model.

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](media/image46.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](media/image47.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image48.png)

4. Press `Load`.

	![](media/image49.png)

5. Press `Close”`

	![](media/image50.png)

<a name="backuprelativeorientationresults"></a>

##18.8\. Backup Relative Orientation Results

At this point, it is prudent for the operator to backup the project data
in order to have a re-entry point that does not require the re-measure
of tie points.

1. From the SOCET SET menu bar, select `USGS Tools > Backup Orientation`.

    ![](media/image81.png)

2.  **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press “OK”.** (Otherwise the backup will be made in, and for, the
    wrong project!)

    ![](media/image82.png)

    ![](media/image83.png)

3.  Replace `Backup_0` with `_Relative` in the Local folder
    name field. The backup folder will be
    named `<ProjectName>_Relative`.

    ![](media/image148.png)

4.  Press `Backup`.

    ![](media/image149.png)<a name="imagecontrolstage2:verticaladjustmenttomola"></a>

# 19\. Image Control Stage 2: Vertical Adjustment to MOLA<a name="imagecontrolstage3:absoluteorientation"></a>

# 20\. Image Control Stage 3: Absolute Orientation<a name="epipolarpair-wiserectifycontrolledimages"></a>

# 21\. Epipolar (Pair-Wise) Rectify Controlled Images<a name="generatedtm"></a>

# 22\. Generate DTM<a name="editdtm"></a>

#23\. Edit DTM<a name="generateorthorectifiedimages"></a>

# 24\. Generate Orthorectified Images<a name="exportdtmsandorthoimages"></a>

#25\. Export DTMs and Orthoimages<a name="conversionofisis3cubetoarccompatibleformats"></a>

# 26\. Conversion of ISIS3 Cube to ARC Compatible Formats