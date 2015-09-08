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
19.1\.  [Update Tie Points to Vertical (Z) Control](#updatetiepointstoverticalzcontrol)  
19.2\.  [Restore Original (A-priori) Support Files](#restoreoriginala-priorisupportfiles)  
19.3\.  [Bundle Adjustment](#bundleadjustment-1)  
19.4\.  [Point Weights Refinement](#pointweightsrefinement)  
19.5\.  [Point Re-Measurement Process](#pointre-measurementprocess-1)  
19.6\.  [Re-Load Images](#re-loadimages-1)  
19.7\.  [Backup Vertical Adjustment Results](#backupverticaladjustmentresults)  
20\.  [Image Control Stage 3: Absolute Orientation](#imagecontrolstage3:absoluteorientation)  
20.1\.  [Overview](#overview)  
20.2\.  [Evaluate MOLA Tracks for Horizontal (XYZ) Control](#evaluatemolatracksforhorizontalxyzcontrol)  
20.3\.  [Determine Horizontal Control Point](#determinehorizontalcontrolpoint)  
20.4\.  [Absolute Orientation Setup](#absoluteorientationsetup)  
20.5\.  [Measure Horizontal Control Point](#measurehorizontalcontrolpoint)  
20.6\.  [Iterative Steps to Fine-Tune XYZ Control Point](#iterativestepstofine-tunexyzcontrolpoint)  
20.6.1\.  [\*\*Restore Original (A-Priori) Support Files](#\*\*restoreoriginala-priorisupportfiles)  
20.6.2\.  [\*\*Bundle Adjust](#\*\*bundleadjust)  
20.6.3\.  [\*\*Re-Load Images](#\*\*re-loadimages)  
20.6.4\.  [\*\*Evaluate Horizontal Shift of Stereo Model](#\*\*evaluatehorizontalshiftofstereomodel)  
20.6.5\.  [\*\*Re-Position Current Horizontal Control Point](#\*\*re-positioncurrenthorizontalcontrolpoint)  
20.6.6\.  [\*\*Select Different Horizontal Control Point](#\*\*selectdifferenthorizontalcontrolpoint)  
20.7\.  [Update Vertical (Z) Control](#updateverticalzcontrol)  
20.8\.  [Restore Original (A-priori) Support Files](#restoreoriginala-priorisupportfiles-1)  
20.9\.  [Final Bundle Adjustment](#finalbundleadjustment)  
20.10\.  [Point Weights Refinement](#pointweightsrefinement-1)  
20.11\.  [Point Re-Measurement Process](#pointre-measurementprocess-2)  
20.12\.  [Re-Load Images](#re-loadimages-2)  
20.13\.  [Backup Absolute Orientation Results](#backupabsoluteorientationresults)  
21\.  [Epipolar (Pair-Wise) Rectify Controlled Images](#epipolarpair-wiserectifycontrolledimages)  
21.1\.  [Load Controlled Images](#loadcontrolledimages)  
21.2\.  [Generate Epipolar Rectified Images](#generateepipolarrectifiedimages)  
22\.  [Generate DTM](#generatedtm)  
22.1\.  [Load Epipolar Rectified Images](#loadepipolarrectifiedimages)  
22.2\.  [Next Generation Automatic Extraction (NGATE)](#nextgenerationautomaticextractionngate)  
22.2.1\.  [Create a New DTM](#createanewdtm)  
22.2.2\.  [Images Tab](#imagestab)  
22.2.3\.  [DTM Properties Tab](#dtmpropertiestab)  
22.2.4\.  [NGATE Properties Tab](#ngatepropertiestab)  
22.2.5\.  [Seed DTM Tab](#seeddtmtab)  
22.2.6\.  [Run NGATE](#runngate)  
22.3\.  [Convert NGATE DTM to AATE format](#convertngatedtmtoaateformat)  
22.3.1\.  [Copy/Save NGATE DTM using Interactive Terrain Edit (ITE)](#copy/savengatedtmusinginteractiveterraineditite)  
22.3.2\.  [Update AATE Header File](#updateaateheaderfile)  
22.4\.  [Replace strategy file for AATE](#replacestrategyfileforaate)  
22.5\.  [Adaptive Automatic Terrain Extraction (AATE)](#adaptiveautomaticterrainextractionaate)  
22.5.1\.  [Load NGATE DTM for AATE process](#loadngatedtmforaateprocess)  
22.5.2\.  [Run AATE](#runaate)  
23\.  [Edit DTM](#editdtm)  
23.1\.  [Loading a Project](#loadingaproject)  
23.2\.  [Set the stereo display, planar monitor settings](#setthestereodisplayplanarmonitorsettings)  
23.3\.  [Start Interactive Terrain Edit (ITE)](#startinteractiveterraineditite)  
23.4\.  [Setting graphical display options](#settinggraphicaldisplayoptions)  
23.4.1\.  [Method 1:](#method1:)  
23.4.2\.  [Method 2:](#method2:)  
23.5\.  [Setting cursor preferences](#settingcursorpreferences)  
23.6\.  [SOCET SET Interactive Terrain Editing](#socetsetinteractiveterrainediting)  
23.7\.  [FAQ](#faq)  
24\.  [Generate Orthorectified Images](#generateorthorectifiedimages)  
24.1\.  [Move or Delete Enhancement Files](#moveordeleteenhancementfiles)  
24.2\.  [Run Calc Ortho Boundary](#runcalcorthoboundary)  
24.3\.  [Orthophoto Generation](#orthophotogeneration)  
24.3.1\.  [Start Tab](#starttab)  
24.3.2\.  [Input Tab](#inputtab)  
24.3.3\.  [Output Tab](#outputtab)  
24.3.4\.  [Options Tab](#optionstab)  
24.3.5\.  [Run Orthophoto](#runorthophoto)  
25\.  [Export DTMs and Orthoimages](#exportdtmsandorthoimages)  
25.1\.  [Brief Overview](#briefoverview)  
25.2\.  [Export DTMs](#exportdtms)  
25.3\.  [Export Orthoimage(s)](#exportorthoimages)  
25.4\.  [Transfer Files to ISIS Processing Machine](#transferfilestoisisprocessingmachine)  
25.4.1\.  [File Transfer for USGS Astrogeology Guest Facility Users](#filetransferforusgsastrogeologyguestfacilityusers)  
25.5\.  [Generate ISIS3 Cubes](#generateisis3cubes)  
26\.  [Conversion of ISIS3 Cube to ARC Compatible Formats](#conversionofisis3cubetoarccompatibleformats)  
26.1\.  [Coordinate System Compatibility Requirements for ArcMap](#coordinatesystemcompatibilityrequirementsforarcmap)  
26.2\.  [ISIS3 Cubes Compatible with ArcMap 10+](#isis3cubescompatiblewitharcmap10+)  
26.3\.  [Conversion to GeoTiff](#conversiontogeotiff)  
26.4\.  [Conversion to JP2](#conversiontojp2)  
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
2.  *Enter your Username*: `.\\dpw-user#`

	Where `#` is the last two digits of the igswzawg… number on each machine. See the ID label on the top of the Planar monitor associated with your workstation.
	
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
    
![](hirise/media/image2.png)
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
folder path defined `by D:\\DATA\\<ProjectName>`, and all images in
a folder path of `E:\\IMAGES\\<ProjectName>`.

Files will be transferred between the local
`D:\\DATA\\<ProjectName> and E:\\IMAGES\\<ProjectName>`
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
directory as `<ProjectName>` from this point on in this tutorial.
The UNIX command to create the directory is:

`mkdir <ProjectName>`

*Note: The `<` and `>` characters surrounding ProjectName is syntax for a variable name and not part of the command.*

<a name="createimagesubdirectories"></a>

## 4.2\. Create image subdirectories

Under `<ProjectName>`, create separate directories for each imageto process (`<imgdir>`). We suggest that `<imgdir>` be the
image name, e.g., PSP\_001714\_1415. UNIX commands are:

	$ cd <ProjectName>
	$ mkdir <imgdir1>
	$ mkdir <imgdir2>

<a name="downloadtheimages"></a>

## 4.3\. Download the images

*NOTE: This requires special permission and an account on PIRL.*

Download the RED balanced cubes (\*RED\*.balance.cub) into each `< ProjectName/<imgdir>` directory, as in the following examples.

	$ cd <ProjectName><imgdir>`

1.  rsync balanced cubes as follows:
		
		$ rsync -rltvz hisync.lpl.arizona.edu::hirise_data/HiStitch/ESP/<ORB_dir>/<ESP_dir>/\*RED*\.cub
		
2.  rysnc color cubes as follows:

		$ rsync -rltvz hisync.lpl.arizona.edu::hirise_data/HiColorNorm/ESP/<ORB_dir>/<ESP_dir>/\*COLOR*\.cub

<a name="imagequalityevaluation"></a>

## 4.4\. Image Quality Evaluation

Use the ISIS program *qview* to display the cubes before processing, and examine their quality. This step is intended to make sure the images do not have any signal-to-noise/haze problems (see Figure 1) that will make them undesirable for automatic DEM extraction. Steps are:

1. Activate the graphics viewing utility for the UNIX environment. For
    the Guest Facility accounts, activate the Xming utility from the
    tool bar.

2.  Initiate the current ISIS release as follows:
	
		$ setisis isis3

3.  Then enter the qview command as follows:

		$ qview <image_id>.balance.cub

![](media/image4.png)![](media/image5.png)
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

-   *Bring `<output\_flat\_file>` into MS EXCEL*

-   *Calculate the difference of RegLine-FromLine*

-   *Make a plot of the differences. *

The relative oscillation of the RegLine-FromLine difference gives an indication of the jitter in pixels, as shown in Figure 2.

![](media/image6.png)
*Figure 2. hijitreg flat file imported into excel, and Regline
-Fromline calculated (see the red field)*

Evaluate the relative magnitude of the plot– not the absolute value of RegLine-FromLine, to determine the amount of jitter. Jitter that is less than 2 pixels is very workable, as in the example shown in Figure 3.

![](media/image7.png)
*Figure 3. Example plot of acceptable jitter.*

If the overall jitter is between 2 - 3 pixels, you *may* have problems. At 4 pixels, you will *definitely* have problems.

If the jitter and image quality are acceptable, create a listing of *RED*.balance.cub files in `<ProjectName>`/`<imgdir>` and then run hi4socet.pl (details below). hi4socet.pl performs ISIS3  processing on HiRISE RED CCDs to generate a \*.raw and a \*\_keywords.lis file for transfer to your SOCET SET workstation. Specifically, hi4socet.pl:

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
needed for the creation of `<ProjectName>` in SOCET SET. Simply run
*hidata4socet.pl* within working directory `<ProjectName>` as
follows:

```
> cd <ProjectName>
>hidata4socet.pl <ProjectName> <imgdir1>/<noproj_img1> <imgdir2>/<noproj_img2>
```

Where: 

* ProjectName = Name of the SOCET SET project
* `<imgdir1>`/`<noproj\_img1>` = First noproj'ed image of a stereo pair
* `<imgdir2>`/`<noproj\_img2>` = Second noproj'ed image of a stereo pair

The output products of hidata4socetl.pl are as follows:

1. A MOLA DEM as an ISIS3 cube and an ascii ARC Grid. The MOLA DEM will
be stored in `<ProjectName>`/MOLA\_DEM and named
`<ProjectName>`\_mola.cub and `<ProjectName>`\_mola.asc.

2. The MOLA track data as a Shapefile and a table file. The track data
will be stored in `<ProjectName>`/MOLA\_TRACKS. Shapefile will be
named `<ProjectName>`Z.shp. The table file will be named
`<ProjectName>`.tab. (Other miscellaneous files will also be stored
in `<ProjectName>`/MOLA\_TRACKS, but are not directly used in the
stereo processing.)

3. A file listing the geographic reference point coordinate and
elevation range of the stereo-overlap area. This file will be named
`<ProjectName>`\_SS\_statistics.lis, and located in
`<ProjectName>`.<a name="socetsetworkstationsetup"></a>

#5\. SOCET SET Workstation Setup

<a name="socetsetrootpaths"></a>

## 5.1\. SOCET SET root paths

There are three primary paths defined in the SOCET SET defaultconfiguration. These paths are site dependent, and are:

*`<install\_path>` = The path for executables and system level support files in the SOCET SET application suite. At the Astrogeology Guest Facility, this path is C:\\SOCET\_SET\_5.6.0.

*`<data\_path>` = The default root path to the various project folders and project files (\*.prj). At the Astrogeology Guest Facility, this path is D:\\DATA.

*`<image\_path>` = The default root path to imagery for various project folders. At the Astrogeology Guest Facility, this path is E:\\IMAGE.

In the case of a project named`<ProjectName>`, SOCET SET will expect to find all images in a folder path of`<image\_path>\<ProjectName>` (e.g., `E:\\IMAGES\\<ProjectName>`), and all data for the project in a folder path defined by`<data\path><ProjectName>` (e.g., `D:\\DATA\\ProjectName>`).

<a name="planerstereodisplaycalibration"></a>

## 5.2\. Planer Stereo Display Calibration

In order to see 3D (stereo) correctly, it is important to have the two
screens meet the beam splitter display device at sympathetic angles;
this is accomplished by adjusting the beam splitter set screws to change
the orientation of the beam splitter relative to the two display
monitors. If the display appears “de-focused” it is necessary to make
these adjustments before the measurement process is begun, in order to
reduce the eye strain associated with the stereo viewing process.

![](media/image8.png)

<a name="startingsocetset"></a>

## 5.3\. Starting SOCET SET

The very first step is to locate the following icon on the Windows
Desktop. Double click on this icon to start SOCET SET, and wait until
all components are activated.

![](media/image9.png)

<a name="statusmessagewindow"></a>

## 5.4\. Status Message Window

The Status Message Window should come up automatically (usually in the
lower left corner of the console monitor.) This window captures status
messages and error messages issued by SOCET SET, and is helpful to have
open at all times.

![](media/image10.png)

If the Status Message window did not come up, do the following:

From the SOCET SET menu bar, select `Tools > Status Message`.

![](media/image11.png)
 <a name="createasocetsetproject"></a>

# 6\. Create a SOCET SET Project

For HiRISE stereo processing, create a project in Geographic Coordinates, using Mars2000 as the datum. (Note that SOCET SET also allows a project in a map projection. This would generally be needed only if the project is (a) polar and (b) spans a large range of latitudes.)

<a name="launchtheprojecteditor"></a>

## 6.1\. Launch the Project Editor

From the SOCET SET menu bar, select `“Project” > “Create/Edit Project”`.

![](media/image12.png)

<a name="createanewproject"></a>

## 6.2\. Create a new project

Select `“File” > “New”`

![](media/image13.png)

<a name="setthedatum"></a>

## 6.3\. Set the Datum

1. Press the box next to the datum field to bring up the `“Select a Datum”` window.

	![](media/image14.png)
	
2.  Right-Click on the down arrow in the selection window to display drop-down box of options.
	
	![](media/image15.png)
	
3. Scroll about 90% down the list, *or* press the letter M to skip down the list to the datums starting with the letter M. Select `Mars2000` and then press `OK`.
	
	![](media/image16.png) ![](media/image17.png)

<a name="setthecoordinatesystem"></a>

## 6.4\. Set the Coordinate System

For SOCET SET projects in Geographic Coordinates, you must enter a reference latitude and longitude coordinate (this is equivalent to the center longitude and center latitude of the equi-rectangular map projection.)

The reference latitude and longitude coordinates can be found in the SOCET SET project statistics file, generated by `hidata4socet.pl`.

 1. Use a text editor to open `<ProjectName>_SS_statistics.lis`. For columnGuest Facility Users, this file is located in `Z:\\<ProjectName>` and
    named `<ProjectName>_SS_statistics.lis`.
 	
 	![](media/image18.png)
 	
 2. On the Create/Edit Project window, Left-Click on the down arrow next to Coordinate System name to display drop-down box of options and select Geographic.
 
 	![](media/image19.png) ![](media/image20.png)
 	
 3. You will be prompted to enter a reference point within the project in Degrees Minutes Seconds (DMS) format. Enter the coordinate listed in `<ProjectName>_SS_statistics.lis` file generated by `hidata4socet.pl`. Then press `OK`.

	![](media/image21.png)
	
4. Do not close `<ProjectName>_SS_statistics.lis` yet. It is needed again, below.

5. Keep the default Lat/Lon Format definition: DD:MM:SS
	
	> Note: We’ve tried using a lat/lon format of decimal degrees, but found in some cases the lat/lon format is in DMS regardless. So we are sticking with DMS throughout SOCET SET processing.
	
	![](media/image22.png)

6. Keep the default Units definition: Meters

	![](media/image23.png)

<a name="selectaverticalreference"></a>

## 6.5\. Select a vertical reference

1. Press the `Ellipsoid` radio button (this should be the default).

	![](media/image24.png)
	
2. For the Min and Max Ground Elevations, enter the minimum and maximum elevations listed in the project statistics file generated by `hidata4socet.pl <ProjectName>_SS_statistics.lis`.
	
	> Note: A rough estimate of the expected elevation range over the project area is all that is needed.

	![](media/image25.png)
	
3. Now close `<ProjectName>_SS_statistics.lis`.

<a name="definethelocationoftheimagesfolder/directory"></a>

## 6.6\. Define the location of the images folder/directory

1. Press the box next to the Location field to bring up a selection window.

	![](media/image26.png)
	
2. Press `Edit Locations` to add a directory/folder to the File Location list.

	![](media/image27.png)
	
3. The WordPad editor will be initiated. **Scroll to the bottom of the file.** Enter your desired location/folder name following the format of the location.list file, then save and exit from WordPad.
    
    >Note: (1) Do not use tab in editing the File locations information
    as it will lead to errors in intrepretation by SOCET SET. **(2) We
    scroll to the bottom of the list because the top three lines define
    a default images folder, and the default should not be changed.**

	![](media/image28.png)

4. From the File Location window (it remained open while editing the location.list file), you can now scroll to the bottom of the list and select your location/folder for the project to store and create images in.

	> Note: If your folder name is not listed, press `Cancel` and reopen the file (by pressing the box next to Location field) to see your folder name.

	> Note: Upon data entry the window may report that there is “no such directory”, it is safe to ignore this prompt and continue. (The directory will be created for you once project creation is complete.)
	
	![](media/image29.png)

<a name="createtheprojectfilesandfolders"></a>

## 6.7\. Create the Project Files and Folders

1. Select `File > Save As`.

	![](media/image30.png)
	
2. Enter the name of the project in the pop-up window, then press “OK”.

	![](media/image31.png)
	
	If the images folder did not previously exist (set in the previous section), SOCET SET will now create it, along with the data folder.
	For an elevation range below -300 meters, or greater than 10000 meters, you will get a warning message. This warning can be ignored for non-Earth projects.
	
	![](media/image32.png)
	
3. Select `File > Exit`.
	
	![](media/image33.png)<a name="loadproject"></a>

#7\. Load Project

1. From the SOCET SET menu bar, select `File > Load Project`.
![](media/image34.png)
2. From the pop-up window, scroll to find your project (the list of projects is in alphabetical order), select it and press `OK`.
![](media/image35.png)<a name="transferfilestosocetsetworkstation"></a>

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

![](media/image36.png)

<a name="transferimagesandkeywordsfilesinto`e:\\images\\<projectname>\\isis`"></a>

### 8.1.2\. Transfer Images and Keywords files into `E:\\IMAGES\\<ProjectName>\\ISIS`

1. Navigate into `E:\\IMAGES\\<ProjectName>\\ISIS`.
2. Open a second Windows Explorer window, and navigate into `Z:\\<ProjectName>\\<image>`.
3. Copy the `campt_<image>.prt`, `<image>.raw` and `<image>_keywords.lis` files into `E:\\<ProjectName>\\ISIS`. Repeat for all images processed
    in `Z:\\<ProjectName>`.
4. Note that there are no subfolders under `E:\\<ProjectName>\\ISIS`.

![](media/image37.png)

<a name="transfermoladata"></a>

### 8.1.3\. Transfer MOLA Data

1. Navigate into `D:\\DATA\\<ProjectName>`.
2. Open a second Windows Explorer window, and navigate into `Z:\\<ProjectName>`.
3. Copy the `MOLA_DEM` and `MOLA_TRACKS` folders from `Z:\\<ProjectName>` into `D:\\DATA\\<ProjectName>`.

![](media/image38.png)<a name="importpushbroom/linescannerimages"></a>

# 9\. Import Pushbroom/Linescanner Images

1. Select `USGS Tools > Imports > Import Pushbroom`.

	![](media/image39.png)
	
2. From the USGS Import Pushbroom window, if the project listed is your current project confirm the Project by clicking the `Project File` checkbox. Otherwise press `Project File…` to bring up the `Project_Selection` window, select the current project, and press `OK`.
	![](media/image40.png) ![](media/image41.png)
	
3. Press `Image Path…` and navigate to the project’s `E:\\IMAGES/<ProjectName>/ISIS` folder. Then press `OK`.
>Note: The ISIS folder MUST contain the `<image>_keyword.lis` and `<image>`.raw files.

	![](media/image42.png)
	
4. Either select Individually the images required for the project or use the `Select All` button to import all the images in the list.
	
	![](media/image43.png)
	
5. Press `Execute`, and the utility will populate then execute program `import_pushbroom` to build the required images and project support files.
	> Note: This utility expects that the image name and the keywords file are in agreement with each other, with `_keyword` appended to the base file name. For example, An Image file named `Image_123.raw` should have an associated keywords file of `Image_123_keyword.lis`.
	
	If your import fails then please verify that the naming convention is correct.
	
6. Close the Command Prompt Window when import is complete for all images selected.<a name="loadimages"></a>

#10\. Load Images

1. From the SOCET SET menu bar, select `File > Load Images`.

	![](media/image44.png)
	
2. Select a Left and Right Image to display in the stereo monitor by clicking on the image id in the Left and Right panels. (Selected images will be highlighted.)
	
	![](media/image45.png)
	
	> Note: 
	    
	> 1. For image display, it does not matter which image you choose for the left or right “eye”. SOCET SET will align the images for best stereo viewing regardless of the order selected, however, you will notice a 180 degree rotation of the stereo pair depending on the order you select the images.

	> 2. The Refresh button only refreshes the list of images, it does not actually reload images. Press the “Refresh” button if there are newly created images not showing up on the list.

3. Under `View Control Panel` settings: Ensure that `View = 1` and that `Load Point` is selected.

	![](media/image46.png)
	
4. Press `Load`.

	![](media/image47.png)
	
5. Press `Close`

	![](media/image48.png)<a name="establishstereodisplaysettings"></a>

# 11\. Establish Stereo Display Settings

<a name="view1windowsettings"></a>

## 11.1\. View 1 Window Settings

Below is an example of the settings typically used for View 1, and may vary depending on system and data uniqueness. These settings are to be established on the View 1 window (the stereo display monitor).

![](media/image49.png)

<a name="trackingsensitivity"></a>

## 11.2\. Tracking Sensitivity

Tracking sensitivity controls the movement and speed of the TopoMouse (i.e., extraction cursor.) Before proceeding, please check that the
**tracking sensitivity** is correct for the TopoMouse (details below.)

Also, if SOCET SET crashes, the tracking sensitivity values are typically lost, and the TopoMouse behaves poorly. When this happens, you
must reset the values.

1. From the SOCET SET menu bar, select `Preferences > Tracking Sensitivity`.

    ![](media/image50.png)
    
2. In the diagonal of the upper matrix, enter 0.1, 0.1, **-**0.1 for X, Y and Z motion, respectively, and zeros everywhere else. Then press `Close`. *Note that the Z motion is a negative value.*

    ![](media/image51.png)
    
3. Press `Yes` on the pop-up window to save the new values for future sessions.
    ![](media/image52.png)<a name="importmolaarcgriddtm"></a>

# 12\. Import MOLA ArcGrid DTM

 1. From
    the SOCET SET menu bar, select `Preparation > Import > Terrain > ArcGrid`.
    
    ![](media/image53.png)
    
2. Press the button next to the `Input ASCII ARC GRID File` field to bring up a file selection window.
    
    ![](media/image54.png)
    
3. Navigate to `D:\\DATA\\<ProjectName>\\MOLA_DEM`. Select `<ProjectName>_mola.asc`, and press `Open`.
    
    ![](media/image55.png)
    
4. Enter output DTM File name.

    > The easiest way is to copy/paste the input name without the .asc extension.
    
    > Then press the return key and SOCET SET will automatically add the path and dth extension.
    
    ![](media/image56.png)
    
5. Set the Cell size Format to Decimal Degrees. Right-Click on down arrow to display drop-down box of options and select Decimal Degrees.
    
    ![](media/image57.png)
    
6. Press `Start` to import the MOLA ARC Grid.
   
    ![](media/image58.png)
    
7. Select `File > Exit` when import is finished.
    
    ![](media/image59.png)

<a name="verifymoladtmimport"></a>

## 12.1\. Verify MOLA DTM Import

Display the MOLA DTM as contours using Interactive Terrain Edit (ITE) to verify the import.

1. From the SOCET SET menu bar, select `Extraction > Terrain > Interactive Edit`.
    
    ![](media/image60.png)
    
2.  Select `File > Open DTM…` on the ITE window.
    
    ![](media/image61.png)
    
3.  Select `<ProjectName>_mola` and press `OK`.
    
    ![](media/image62.png)
    
4.  Press the `Setup DTM Graphics` icon on the ITE window.
    
    ![](media/image63.png)
    
5.  On the Preferences window, Left-Click on down arrow next to the Mode field to display drop-down box of options, and select
    Editable Contours.
    
    ![](media/image64.png)
    
6. Set the Contour Interval field to 50.0, and press `OK`.
    
    ![](media/image65.png)
    
7.  Press the `Draw Terrain Graphics` icon on the ITE window. The MOLA contours will be drawn on the View 1 (stereo display).
    
    ![](media/image66.png)
    
8.  When the MOLA Grid import is verified, select `File > Exit` on the ITE window.
    
    ![](media/image67.png)
  <a name="importmolatracksshapefile"></a>

# 13\. Import MOLA TRACKS Shapefile

1. From the SOCET SET menu bar, select `Preparation > Import > Features > Shapefile`.
    
    ![](media/image68.png)
    
2.  Select `File > Open Shapefiles…` in the Shapefile Import window.
    
    ![](media/image69.png)
    
3.  Navigate to `D:\\DATA\\<ProjectName>\\MOLA\_TRACKS`. Select `<ProjectName>Z.shp`, and press `Open`.
    
    ![](media/image70.png)
    
4. Enter the Output FDB name without an extension. Then press the enter
    key and SOCET SET will add the project data path and file extension.
    
    ![](media/image71.png)
    
5. Turn on radio button for `Generate New File`, and press `Start` to import the MOLA Track Points.
    
    ![](media/image72.png)
    
6.  Select `File > Exit` when import is finished.
    
    ![](media/image73.png)

<a name="verifymolatrackimport"></a>

## 13.1\. Verify MOLA Track Import

Display the MOLA Track points using Feature Extraction (FE) to verify
the import.

1. From the SOCET SET menu bar, select `Extraction > Feature > Feature Extraction`.
    
    ![](media/image74.png)
    
2.  Select `File` > Open FDB…` in the FE window.
    
    ![](media/image75.png)
    
3.  Select `<ProjectName>_mola_tracks`, then press `OK`.
    
    ![](media/image76.png)
    
4.  The Feature Extraction tool should have defaulted to `Auto Draw` On, and the Tracks should be drawn on View 1. If not, press the `Draw` icon to draw the Tracks.
    
    ![](media/image77.png)
    
5.  When the MOLA Track import is verified, select `File > Exit` on the FE window.
    
    ![](media/image78.png)<a name="backuporiginalimagesupportfiles"></a>

# 14\. Backup Original Image Support Files

Before beginning the image control procedure, store a copy of the original (a-priori) support files in a subfolder of the project’s data folder named `<ProjectName>_Original`. Throughout the control procedure, we will copy the contents of this subfolder back into the project’s data folder for a clean adjustment, or to reset the support files if an adjustment diverges.

1. From the SOCET SET menu bar, select `USGS Tools > Backup Orientation`.
    
    ![](media/image79.png)
    
2. **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press “OK”.** (Otherwise the backup will be made in, and for, the
    wrong project!)
    
    ![](media/image80.png)
    ![](media/image81.png)
    
3. Replace **Backup_0** with **_Original** in the Local folder name field.
    
    ![](media/image82.png)
    
4. Press `Backup`.
    
    ![](media/image83.png)<a name="setupofextractioncursorforbeginners"></a>

# 15\. Setup of Extraction Cursor For Beginners

Experienced operators will normally use a very small dot for their extraction cursor (also known as a floating mark), but this type of floating mark will usually prove to cause eye fatigue and pointing errors for novice operators. The following is a recommendation only and not crucial to stereo processing.

1. From the SOCET SET menu bar, select `Preferences > Cursor/Graticle Editor`.

    ![](media/image84.png)
    
2. The following window will become active.
    
    ![](media/image85.png)
    
3.  The following recommended settings will yield the cursor shown below:

  | Cursor Style 		|	Cross |
|-------------------|--------|
|Color 				|	Yellow, or a Color Highly Visible on BW image|
|Center Point 		|	On|
|Cursor Size 			|	99|
|Break Size 			|	20|
|Circle Radius 		|	1 |

  ![](media/image86.png)
	
4. Select `File > Exit` on the Cursor/Graticule Editor window.<a name="determinenadir-mostimageforimagecontrol"></a>

#16\. Determine Nadir-Most Image for Image Control

During the Relative Orientation and Vertical Adjustment to MOLA image control stages, we will hold the nadir-most image. To determine which is
the nadir most, use a text editor to open the `campt_<image>.prt` files in `E:/IMAGES/<ProjectName>/ISIS`, and make note of the image with the smallest Emission Angle.

![](media/image87.png)<a name="imagecontroloverviewandnamingconvention"></a>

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

    ![](media/image88.png)
    
2. Press the box next to the `Triangulation file` field to bring up a file selection window.
    ![](media/image89.png)
3. Enter `<ProjectName>_Relative` as the name of triangulation file and press `Save`.
    ![](media/image90.png)
4. Press `Setup`.
    ![](media/image91.png)
5. In the Setup window, press `Add`.
    ![](media/image92.png)
    
    > Note that in the Setup Window, the Ground Point File: (to be created) will automatically be named after the project name.
6. In the Strip ID Sequence box, use the default value of 1, and press `OK`.
    ![](media/image93.png)
7. You will be prompted to Select Support Files. Do this by highlighting each image in the `Available` list and moving them to
    `Selected` list via the arrow buttons. Press `OK` when done.
    ![](media/image94.png)
8. The selected images are now listed in the Setup window. Select the nadir-most image, and press `Image Data…`.
    ![](media/image95.png)
9. In the Image Data window:

    a.  make sure no check boxes are checked in the Adjust field.
    
    b.  Turn on radio button `Selected Image(s) Only` in the `Apply To` section.

    c.  Press “OK”.

	> Note: 
	
	> 1) Not allowing any parameters to adjust holds this image to it’s a-priori position and pointing.

	> 2) Please ignore the values listed in the Accuracy field, as they may not be applicable to the setup in certain cases
![](media/image96.png)
10. Go back to the Setup window. Select the Support file of the other image, and press `Image Data…`.
![](media/image97.png)
11. In the Image Data window:
 
    a.  Turn on the check boxes for the parameters listed below, and enter the corresponding accuracy values. (All other parameters are off. If a parameter is checked, it will be allowed to adjust. If it is not checked, it will remain unchanged when the triangulation is run.)

    b.  Turn on radio button `Selected Image(s) Only` in the `Apply To` section.

    c.  Press `OK`.
 ![](media/image98.png)
	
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

    ![](media/image99.png)

13. Select `File > Save Triangulation File` in the Automated Triangulation window.
    ![](media/image100.png)

<a name="tiepointdistribution"></a>

## 18.2\. Tie Point Distribution

Using Interactive Point Measurement (details below), we will measure ***two*** “tie points” per region, as distributed in 8 regions shown here, for a minimum of 16 points. This point distribution is called “Buddy Points”, and aids in highlighting poor image measurements when solving a bundle adjustment.

> NOTE: We want to convert as many of these tie-points to z-only control in the Vertical Adjustment to MOLA stage, ***so when possible avoid steep slopes areas.***
![](media/image101.png)

<a name="interactivepointmeasurementsetup"></a>

## 18.3\. Interactive Point Measurement Setup

1. Ensure that the `View 1` window in the stereo display is set for stereo mode.
2. Be seated squarely in front of the stereo display (with stereo viewing glasses).
3. Press `Interactive Point Measurement` from the Automated Triangulation window.
    ![](media/image102.png)
4. Press `Settings` in the Interactive Point Measurement (IPM) window.
    ![](media/image103.png)
5. In the Settings for IPM window, check the `Auto Img List` box, then press “Close”.
    ![](media/image104.png)
    
<a name="manualtiepointmeasurement"></a>

## 18.4\. Manual Tie Point Measurement

1. In the IPM window:

    a.  Right Click in the Point ID field.

    b.  Select “Add” in the pop-up window.

    ![](media/image105.png)

2.  On the TopoMouse, use the zoom out button (repeatedly), to view full extents of the stereo model.

    ![](media/image106.png)

3. Move cursor to first (or next) region for tie point measurement.

    ![](media/image107.png)

4.  Use TopoMouse “Zoom in” button (repeatedly) to set view to approximately 8:1 ratio.

    ![](media/image108.png)

5.  Locate an area where terrain is relatively continuous with minimal slope, and move extraction cursor to that location.

    ![](media/image109.jpeg)

6.  In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image110.png)

7. Clear parallax by moving the Right image only and place the extraction cursor on the ground. You may use the Z wheel to fine-tune the height adjustment of the extraction cursor after Y-parallax is removed.

    ![](media/image111.png)

    >Note: You need to practice the placement of the cursor on the
    ground several times, until you have clear sense of when it is above
    or below the ground. See Appendix: A-3 Placing Dot on the Ground.

8. Use the TopoMouse “Zoom In” button (repeatedly) to set view to 1:1 ratio.

    ![](media/image112.png)

9.  In the IPM window, Unlock the Left image by unchecking its Lock box.

    ![](media/image113.png)

10. Refine the extraction cursor position to a highly discernible location that is representative of surrounding terrain and free of high relief or slope. **Do not measure edges of shadows**, because shadows “move” between image scenes, and the extraction cursor will not be truly on the ground.

    ![](media/image114.jpeg)

11. In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image115.png)

12. Refine the parallax removal (at ground level) by moving the Right image only. In other words, put the dot on the ground.

    >Note: Experienced analysts with good stereo acuity to recognize
    when auto-correlation has correlated to a false positive result, may
    want to use the “Auto-Two” feature in this step. For details, see
    Appendix: A6.1 Auto Two Feature in IPM.

13. Press `Sample` on the IPM window to collect the point measurement.

    >Note: Sample stores the measurement in computer memory only.
    *After Sample is pressed, both images will be locked and measured.*

    ![](media/image116.png)

14. Press `Save` on the IPM window to write the measurement to disk.

    ![](media/image117.png)

15. Start measurement of second (buddy) point in the same region:

    a.  In the IPM window, Right Click in the Point ID field.

    b.  Select `Add` in the pop-up window.

    ![](media/image118.png)

16. Move the extraction cursor to a new location in the current field of view.

17. In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image119.png)

18. Refine the parallax removal (at ground level) by moving the Right
    image only. In other words, put the dot on the ground.

    >Note: Experienced analysts with good stereo acuity to recognize
    when auto-correlation has correlated to a false positive result, may
    want to use the “Auto-Two” feature in this step. For details, see
    Appendix: A6.1 Auto Two Feature in IPM.

19. Press `Sample` on the IPM window to measure the (buddy) point.

    ![](media/image120.png)

20. Press `Save` on the IPM window to write the measurement to disk.

    ![](media/image121.png)

21. **Go To: Step 1 of this section (17.4 Manual Tie Point Measurement),
    and repeat this procedure for each of the regions defined in 17.2
    Tie Point Distribution.**

22. After completing the measurement process for all 8 regions (16 points), press `Close` on the IPM window.

    ![](media/image122.png)

<a name="bundleadjustment"></a>

## 18.5\. Bundle Adjustment

1.  Return to the Automated Triangulation / Full Block menu in the MST,
    and activate the adjustment procedure by pressing `Solve`.

    ![](media/image123.png)

2.  The `Simultaneous Solve` window will open, along with a `Backup` pop-up window. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image124.png)

3.  In the `Simultaneous Solve` window, press `Start` to perform the bundle adjustment.

    ![](media/image125.png)

4.  Once the adjustment is completed, the `Simultaneous Solve` window will be updated with a report of: Number of ground points generated, solution redundancy, and most importantly the RMS residual error (in Image pixels).

    **An acceptable solution has (1) an Image (pixels) RMS of \~0.6 or
    less, and (2) no individual point measurement has an error greater
    than 2 pixels.**

    Press “Results” in the “Simultaneous Solve” window to review the
    error of individual point measurements.

    ![](media/image126.png)

5.  Points in the Residuals window are grouped by Type, and automatically sorted from highest to lowest residual. The Line and Sample fields list the point measurement errors in pixels. In a Relative Orientation, all points are Tie, so inspecting the top of the list will suffice.

    ![](media/image127.png)

6. **If points have pixel errors greater than 2.0 pixels, SKIP TO: 17.6 Point Re-Measurement Process. Otherwise, continue to the next step.**

7.  If the image RMS is < \~0.6 pixels, and the maximum point measurement error is < 2.0 pixels, then press “Close” on the Multi-Sensor Triangulation Residuals window.
 
    ![](media/image128.png)

8. Press `Save` on the simultaneous solve window.

    ![](media/image129.png)

9.  Press `Yes` on the Done pop-up window.

    ![](media/image130.png)

10. Press `Close` on the Simultaneous Solve window.

    ![](media/image131.png)

11. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image132.png)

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

    ![](media/image133.png)

2.  Left-Click on the point to re-measure. The View 1 (stereo display)
    will display the current point measurement.

    ![](media/image134.png)

3.  You have an option of relocating the point or clearing parallax:

    a.  To relocate the point, Un-check the boxes in the `Measured`
        field for both images.

    b.  To remove residual parallax, Un-check the Measured box for the
        Right image only.

	> NOTE: Un-checking a Measured box will also un-Lock the image so it is free to move using the TopoMouse.

	![](media/image135.png)

4.  If you are re-locating the point, place the extraction cursor on the
    feature in the Left image that you would like to measure. Then Lock
    the Left image by checking the box in the Lock field for the
    Left image.

    ![](media/image136.png)

5.  For either option (re-locating the point, or removing residual
    parallax), clear the parallax by moving the Right image only (i.e.,
    put the dot on the ground).

6.  Press `Sample` to collect the point measurement.

    ![](media/image137.png)

7.  Press `Save` to write the measurement to disk.

    ![](media/image138.png)

8.  Repeat re-measurement process for remaining points in the list. (Go
    back to step 2.)

9.  Press `Close` after all points in the list are re-measured.

    ![](media/image139.png)

10. Press `Close` on the Multi-Sensor Triangulation Residuals window.

    ![](media/image140.png)

11. Press `Start` on the Simultaneous Solve window.

    ![](media/image141.png)

12. Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](media/image142.png)

13. **If there are points with larger than 2 pixel errors, Go To: Step 1
    of this section (17.6 Point Re-Measurement Process) and further
    refine the measurements.**

14. If the overall RMS < \~0.6 pixels, and all points have less than
    a 2 pixel error, we will exit Multi-Sensor Triangulation, and
    re-enter it in order to refresh the values stored in
    computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](media/image143.png)

15. Press `Close` on the Simultaneous Solve window. (Do Not
    Press `Save`.)

    ![](media/image144.png)

16. Press `No` to Saving Files in the Done pop-up window.

    ![](media/image145.png)

17. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image146.png)

18. From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image147.png)


19. Press `Solve` on the Automatic Triangulation window. (The
    triangulation file, ProjectName\_Relative, should
    load automatically.)

    ![](media/image148.png)

20. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image149.png)

21. Press `Start` on the Simultaneous Solve window.

    ![](media/image150.png)

22. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](media/image151.png)

23. Press `Yes` on the Done pop-up window.

    ![](media/image152.png)

24. Press `Close` on the Simultaneous Solve window.

    ![](media/image153.png)

25. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image154.png)

    Relative Orientation is now complete!

<a name="re-loadimages"></a>

## 18.7\. Re-Load Images

After the Relative Orientation is complete, it is necessary to re-Load
the images in order to view them with the results of the adjustment. You
should now have a parallax-free stereo model.

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](media/image155.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](media/image156.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image157.png)

4. Press `Load`.

	![](media/image158.png)

5. Press `Close”`

	![](media/image159.png)

<a name="backuprelativeorientationresults"></a>

##18.8\. Backup Relative Orientation Results

At this point, it is prudent for the operator to backup the project data
in order to have a re-entry point that does not require the re-measure
of tie points.

1. From the SOCET SET menu bar, select `USGS Tools > Backup Orientation`.

    ![](media/image160.png)

2.  **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press “OK”.** (Otherwise the backup will be made in, and for, the
    wrong project!)

    ![](media/image161.png)

    ![](media/image162.png)

3.  Replace `Backup_0` with `_Relative` in the Local folder
    name field. The backup folder will be
    named `<ProjectName>_Relative`.

    ![](media/image163.png)

4.  Press `Backup`.

    ![](media/image164.png)<a name="imagecontrolstage2:verticaladjustmenttomola"></a>

# 19\. Image Control Stage 2: Vertical Adjustment to MOLA
<a name="updatetiepointstoverticalzcontrol"></a>

## 19.1\. Update Tie Points to Vertical (Z) Control

Utility “Add Vertical Control” adds elevation information based on MOLA
heights to the tie points measured in the Relative Orientation. The tie
points are then flagged as Z-Control points in the ground point file
(GPF).

The “Add Vertical Control” utility will auto-fill the input files based
on the `<ProjectName>` listed. If the grayed out entries are
correct, simply check the boxes next to each field to confirm them.
Otherwise, press the buttons associated with each field to select the
correct files. The following steps detail the procedure.

1.  From the SOCET SET menu bar, select `USGS Tools > Add
    Vertical Control`.

    ![](media/image165.png)

2.  If the project file listed in the `Project File` field is correct,
    check the box next to the Project File field to confirm it.
    Otherwise, press the “Project File…” button to bring up the list of
    projects and select the project from the list.

    ![](media/image166.png)

3.  The input ATF File should be `<ProjectName>_Relative.atf`. Either confirm the “ATF File” listed is correct by checking its check box, or press the “ATF File…” button to select `<ProjectName>_Relative.atf.` (The Ground Point File (GPF) is also listed. It should be `<ProjectName>.gpf`.)

	![](media/image167.png)

4.  The input Grid File should be `<ProjectName>_mola.asc` located
   in the `MOLA_DEM` folder. Either confirm the `Grid File` listed is
   correct by checking its check box, or press the `Grid File…`
   button to
   select `D:\\DATA\\<ProjectName>\\MOLA_DEM\\<ProjectName>_mola.asc`.

	![](media/image168.png)

5.  The input Track File should be `<ProjectName>.tab` located in
    the `MOLA_TRACKS` folder. Either confirm the `Track File` listed is
    correct by checking its check box, or press the `Track File…` button
    to select `D:\\DATA\\<ProjectName>\\MOLA\_TRACKS\\<ProjectName>.tab`.
    (Note: If a Track File does not exist, keep the Track File field
    blank and check the confirmation box.)

    ![](media/image169.png)

6.  Press `Execute`. (If the Execute button is not activated please
    check the confirmation checkboxes.)

    ![](media/image170.png)

7.  Close the window via the upper-right close button.

    ![](media/image171.png)

<a name="restoreoriginala-priorisupportfiles"></a>

## 19.2\. Restore Original (A-priori) Support Files

1.  Open Windows Explorer. Navigate to
    `D:\\DATA\\<ProjectName>\\<ProjectName>_Original`, select
    all the files in the folder, and Copy them.

    >Note: There are more than image support files in this folder, but
    there is no harm copying the extraneous files, and it is quickest to
    just select all the files.

    ![](media/image172.png)

2.  Move up one folder so you are now in `D:\\DATA\\<ProjectName>`,
    and paste the files.

    ![](media/image173.png)

3.  In the pop-up window, check the box in the lower left corner to “do
    this for the next 3 conflicts”, then select “Copy and Replace”.

    ![](media/image174.png)

4.  Close the Windows Explorer window.

<a name="bundleadjustment-1"></a>

## 19.3\. Bundle Adjustment

1.  From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image175.png)

2.  Select `File > Save Triangulation File As…` in the Automated
    Triangulation window.

    >Note: `<ProjectName>\_Relative.atf` was
    automatically loaded. For the Vertical Adjustment to MOLA, no
    changes will be made to the Setup, however, we will provide a more
    meaningful name to the ATF file.

    ![](media/image176.png)

3.  In the pop-up window, enter `<ProjectName>_Rel_VertCtrl`, and
    press `OK`.

    ![](media/image177.png)

4.  Press `Solve` in the Automated Triangulation window.

    ![](media/image178.png)


5.  The `Simultaneous Solve` window will open, along with a `Backup`
    pop-up window. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image179.png)

6.  In the `Simultaneous Solve` window, press `Start` to perform the
    bundle adjustment.

    ![](media/image180.png)

7.  Once the adjustment is completed, evaluate the errors in
    the adjustment.

    **An acceptable solution has (1) an Image (pixels) RMS of \~0.6 or
    less, and (2)no individual point measurement has an error
    greater than 2 pixels**.

    Press `Results` button in the Simultaneous Solve window to review
    error of individual point measurements.

    ![](media/image181.png)

8.  In the Vertical Adjustment procedure, all points are now Z-Control,
    so inspecting the top of the list will suffice.

    ![](media/image182.png)


9.  **If points have pixel errors greater than 2.0 pixels, SKIP TO: 18.4
    Point Weights Refinement. Otherwise, continue to the next step.**

10. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, then Press `Close` on the
    Multi-Sensor Triangulation Residuals window.

    ![](media/image183.png)

11. Press `Save` on the simultaneous solve window.

    ![](media/image184.png)

12. Press `Yes` on the Done pop-up window.

    ![](media/image185.png)

13. Press `Close` on the Simultaneous Solve window.

    ![](media/image186.png)

14. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image187.png)

    Vertical Adjustment is now complete!

15. **SKIP: 18.4 Point Weight Refinement *and* 18.5 Point Re-Measurement
    Process, GO TO: 18.6 Re-Load Images.**

<a name="pointweightsrefinement"></a>

## 19.4\. Point Weights Refinement

*Continuing from 18.3 Bundle Adjustment…*

The previous Relative Orientation adjustment should have met the
criteria of the Image RMS less than \~0.6 pixels, and individual point
errors less than 2.0 pixels. The only change since the Relative
Orientation is that we added elevation estimates to the measured points.
If the Image RMS < \~0.6 pixels; Point Errors < 2.0 pixels
criteria is not met now, the cause is most likely that the weights
(i.e., Accuracy Values) assigned to the elevation estimates by “Add
Vertical Control” are too stringent. We will first evaluate and adjust
Accuracy values. If the criteria of an acceptable solution is still not
met after another bundle adjustment (Solve), then we will re-measure
points.

1. From the `Multi-Sensor Triangulation Residuals` window, record (on a
    piece of paper) the Point ID’s of the points with > 2.0 pixel
    line and/or sample errors. Then close the Residuals window.

    ![](media/image188.png)

2.  Press `Close` on the Simultaneous Solve window. (Do not
    press `Save`.)

    ![](media/image189.png)

3.  Press `No` to Saving Files in the Done pop-up window.

    ![](media/image190.png)

4.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](media/image191.png)

5.  For each point recorded on your list:

    a.  Use the Scroll Bar to the right of the point list, and scroll to
        the point. Click on the point’s Point ID to select it.

     	![](media/image192.png)

    b.  IPM will move the stereo display to the selected point. Look at
        the measurement in stereo. If the point is on a slope, the
        Accuracy assigned to the Z coordinate may be too tight. We
        suggest you **increase the Accuracy by approximately a factor of
        2:** **double click in the Accuracy field for Z, delete the old
        value and type in the new value, then press the enter key.**

      ![](media/image193.png)

6.  When you are done updating Accuracy values, press `Save` then
    `Close` on the IPM window.

    ![](media/image194.png)

7.  Press `Solve` on the Automated Triangulation window.

    ![](media/image195.png)

8.  Press `Start` on the Simultaneous Solve window.

    ![](media/image196.png)

9.  Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](media/image196.png)

10. **If the solution continues to have points with larger than 2 pixel
    errors, the problem may be a bad measurement(s), so GO TO 18.5 Point
    Re-Measurement Process. Otherwise, continue to the next step.**

11. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, we will exit Multi-Sensor
    Triangulation, and re-enter it in order to refresh the values stored
    in computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](media/image198.png)

12. Press `Close` on the Simultaneous Solve window (Do Not
    Press `Save`.)

    ![](media/image199.png)

13. Press `No` to Saving Files in the Done pop-up window.

    ![](media/image200.png)

14. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image201.png)

15. Re-enter MST: From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image202.png)

16. Press `Solve` on the Automatic Triangulation window. (The
    triangulation file, `<ProjectName>_Rel_VertCtrl` should
    load automatically.)

    ![](media/image203.png)

17. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image204.png)

18. Press `Start` on the Simultaneous Solve window.

    ![](media/image205.png)


19. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](media/image206.png)

20. Press `Yes` on the Done pop-up window.

    ![](media/image207.png)

21. Press `Close` on the Simultaneous Solve window.

    ![](media/image208.png)

22. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image209.png)

    Vertical Adjustment is now complete!

23. **SKIP: 18.5 Point Re-Measurement Process, GO TO: 18.6
    Re-Load Images.**

<a name="pointre-measurementprocess-1"></a>

## 19.5\. Point Re-Measurement Process

*Continuing from 18.4 Point Weights Refinement…*

1.  On the `Multi-Sensor Triangulation Residuals` window, Left-Click on
    the Point ID(s) of the points to re-measure. (Hold the Control Key
    down to select multiple points.) Then press `Re-measure Point(s)…`.
    The re-measure point window will now open with the points selected.

    ![](media/image210.png)

2.  Left-Click on the point to re-measure. The View 1 (stereo display)
    window will display the current point measurement.

    ![](media/image211.png)

3.  Un-check the Measured box for the Right image only, to
    remove parallax.

	> NOTE: Relocating the point is not advised because there is now an elevation estimate associated with the point.

	![](media/image212.png)

4.  Clear the parallax by moving the Right image only (i.e., put the dot
    on the ground).


5.  Press `Sample` to collect the point measurement.

    ![](media/image213.png)

6.  Press `Save` write the measurement to disk.

    ![](media/image214.png)

7.  Repeat re-measurement process for remaining points in the list. (Go
    back to step 2.)

8.  After points in the list are re-measured press `Close`.

    ![](media/image215.png)

9.  Press `Close` on the Multi-Sensor Triangulation Residuals window.

    ![](media/image216.png)

10. Press `Start` on the Simultaneous Solve window.

    ![](media/image217.png)

11. Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](media/image218.png)

12. If there are points with larger than 2 pixel errors, repeat the
    Point Re-Measurement Process starting from step 1.

13. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, we will exit Multi-Sensor
    Triangulation, and re-enter it in order to refresh the values stored
    in computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](media/image219.png)

14. Press `Close` on the Simultaneous Solve window (Do Not
    Press `Save`.)

    ![](media/image220.png)

15. Press `No` to Saving Files in the Done pop-up window.

    ![](media/image221.png)

16. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image222.png)

17. Re-enter MST: From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image223.png)

18. Press `Solve` on the Automatic Triangulation window. (The
    triangulation file, `<ProjectName>_Rel_VertCtrl` should
    load automatically.)

    ![](media/image224.png)

19. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image225.png)

20. Press `Start` on the Simultaneous Solve window.

    ![](media/image226.png)

21. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](media/image227.png)

22. Press `Yes` on the Done pop-up window.

    ![](media/image228.png)

23. Press `Close` on the Simultaneous Solve window.

    ![](media/image229.png)

24. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image230.png).

    Vertical Adjustment to MOLA is now complete!

<a name="re-loadimages-1"></a>

## 19.6\. Re-Load Images

After the Vertical Adjustment to MOLA is complete, it is necessary to
re-Load the images in order to view them with the results of the
adjustment.

1. From the SOCET SET menu bar, select `File > `Load Images`.

	![](media/image231.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](media/image232.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image233.png)

4.   Press `Load`.

	![](media/image234.png)

5.  Press `Close`.

	![](media/image235.png)

<a name="backupverticaladjustmentresults"></a>

## 19.7\. Backup Vertical Adjustment Results

At this point, it is prudent to backup the project data in order to have
a re-entry point for the up-coming Absolute Orientation of the stereo
images to MOLA.

1.  From the SOCET SET menu bar, select `USGS Tools >
    Backup Orientation`.

    ![](media/image236.png)

2.  **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press `OK`.** (Otherwise the backup will be made in, and for, the
    wrong project!)

    ![](media/image237.png)

3.  Replace `Backup_0` with `Relative_VerticalControl` in the
    `Local` folder name field. The backup folder will be
    named `<ProjectName>_Relative_VerticalControl`.

    ![](media/image238.png)

4.  Press `Backup`.

    ![](media/image239.png)<a name="imagecontrolstage3:absoluteorientation"></a>

# 20\. Image Control Stage 3: Absolute Orientation
<a name="overview"></a>

## 20.1\. Overview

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

<a name="evaluatemolatracksforhorizontalxyzcontrol"></a>

## 20.2\. Evaluate MOLA Tracks for Horizontal (XYZ) Control


1.  From the SOCET SET menu bar, select `Extraction > Feature >
    Feature Extraction`.

    ![](media/image240.png)

2.  From the Feature Extraction window select `File > Open FDB…`.

    ![](media/image241.png)

3.  Select `<ProjectName>_mola_tracks`, and press `OK`.

    ![](media/image242.png)

4.  Make sure Auto-Draw is on. Press the `Auto-Draw` icon until it
    appears in a depressed state.

    ![](media/image243.png)

5.  Using the Zoom In or Zoom out buttons on the TopoMouse, set the Zoom
    Level to 16:1 in order to have an overview of the relief of the
    tracks and the relief in the stereo model.

    ![](media/image244.png)

6.  Roam the stereo model to discern if horizontal movement of the
    stereo images would better align the stereo model to the altimetry
    (e.g., MOLA) tracks.

    > Note: The images loaded must be from the Vertical Alignment solution so that the tracks are closer to the stereo surface vertically.

    ![](media/image245.png)

7.  **If no trend in terrain shift can be identified, then the Image
    Control process is complete. Close the Feature Extraction window,
    and SKIP to 20 Epipolar (Pair-Wise) Rectify Controlled Images.**

<a name="determinehorizontalcontrolpoint"></a>

## 20.3\. Determine Horizontal Control Point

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

    ![](media/image246.png)

4.  On the View1 (stereo display window), press the `Refresh Graphics`
    icon to remove the anchor point drawn by Coordinate Measurement.
    Wait for the MOLA Tracks to re-draw.

    ![](media/image247.png)

5.  In the Feature Extraction window, hold the Edit icon down to display
    a menu of available `Edit Tools`. Select the `Select` tool.

    > Note: The Edit icon will now appear as a white arrow and should be
    seen in a depressed state. The extraction cursor on the stereo
    display has also changed in color to white.

    ![](media/image248.png)

6.  Move the extraction cursor close to the MOLA Track point of interest
    (i.e., the one that is correlated with a feature in the
    stereo model.) Zoom to 1:1 and refine the placement of the
    extraction cursor if needed.

    ![](media/image249.png)

7.  Press the Left Mouse button on the TopoMouse to select the
    track point.

    ![](media/image250.png)

    The extraction cursor will jump to the MOLA Track point, and the
    selected track point will be displayed as white.

    ![](media/image251.png)

8.  **DO NOT MOVE THE TOPOMOUSE**. (If you think you moved it, re-select
    the track point before proceeding.) On the Coordinate Measurement
    window, select Capture Point. This will record the longitude,
    latitude and elevation of the selected MOLA track point in the
    report section of the Coordinate Measurement window.

    ![](media/image252.png)

9.  On the Coordinate Measurement Tool window, select “Options” >
    “Move To Point”.

    ![](media/image253.png)

    The `Move To Point` window will appear, populated with the
    coordinates of the MOLA Track point.

    ![](media/image254.png)

<a name="absoluteorientationsetup"></a>

## 20.4\. Absolute Orientation Setup

1.  From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image255.png)

2.  Select `File > Save Triangulation File As…` in the Automated
    Triangulation window.

    ![](media/image256.png)

3.  In the pop-up window, enter `<ProjectName>_Abs_XYZ_Ctrl`, and
    press `OK`.

    ![](media/image257.png)

4.  Press `Setup` on the Automated Triangulation window. We will be
    setting up image parameters for an Absolute Orientation (where both
    images will be allowed to adjust.)

    ![](media/image258.png)

5.  In the Setup window, select the oblique image of the stereo pair,
    and press `Image Data…`.

    ![](media/image259.png)

6.  Insure the Adjustable Image Parameters are as shown, Press the radio
    button for `All Images`, and then press `OK`. (These adjustable
    parameters will be copied to the nadir-most image.)

	![](media/image260.png)

 	| Parameter | Accuracy |
 	|-----------|----------|
	| IT pos. bias |  100 m |
	| CT pos. bias |  100 m |
	| Radial pos. bias | 10 m |
	| IT vel. bias  | 13 m/s |
	| CT vel. bias  | 13 m/s |
	| Radial vel. bias | 1.3 m/s |
	| Kappa bias  | 0.1 degree |

<a name="measurehorizontalcontrolpoint"></a>

## 20.5\. Measure Horizontal Control Point

1.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](media/image261.png)

2.  Press `Settings` in the Interactive Point Measurement (IPM) window.

    ![](media/image262.png)

3.  In the Settings for IPM window, make sure the `Auto Img List` box is
    checked, then press `Close`.

    ![](media/image263.png)

4.  Right Click in the Point ID field, and Select `Add` in the
    pop-up window.

    ![](media/image264.png)

5.  IPM will automatically scroll to the bottom of the list to where the
    new point is added. Double left-click on the Point ID of the new
    point to enable editing the default id. Replace the current id
    (e.g., 16) with XYZ and press the enter key.

    ![](media/image265.png)

6.  For this new point, click on its Type field (i.e., the box that says
    Z Ctrl) to bring up the Point Type Options. Select `XYZ Ctrl` from
    the list of options.

    ![](media/image266.png)

7.  From the Move To Point window, Copy the Longitude, Latitude and
    Elevation coordinates, and Paste them into the Coordinates fields
    for the XYZ point. Make sure not to leave behind any negative signs.
    (Alternatively, you can copy the captured coordinates listed in the
    Coordinate Measurement window.)

    ![](media/image267.png)

8.  Set the Accuracy values for the Longitude, Latitude and Z
    coordinates to 1 meter each. (We are going to hold to this
    coordinate tightly.)

    ![](media/image268.png)

9.  On the Move To Point window, press `Move To Point`. This will move
    the extraction cursor to the location of the selected MOLA
    Track point. (The selected track point will still be colored white.)

    ![](media/image269.png)

10. Place the extraction cursor on the feature in the stereo model you
    want to correlate with the selected track point. (Make sure the
    extraction cursor is on the ground.)

    In the following figure, the area circled in red shows an example of
    a selected track point (the white x), and the location of a feature
    to correlate with the track point (the center of the yellow
    extraction cursor).

    ![](media/image270.png)

11. In the IPM window, lock the Left image by checking the Lock box.

    ![](media/image271.png)

12. Refine the parallax removal (at ground level) by moving the Right
    image only. In other words, put the dot on the ground.

13. Press `Sample` on the IPM window to collect the point measurement.

    ![](media/image272.png)

14. Press `Save` on the IPM window to write the measurement to disk.
    Then press `Close`.

    ![](media/image273.png)

15. Select `File > Exit` on the Automated Triangulation window.

    ![](media/image274.png)

<a name="iterativestepstofine-tunexyzcontrolpoint"></a>

## 20.6\. Iterative Steps to Fine-Tune XYZ Control Point

The following steps, preceded with \*\*, are iterative. The process
stops when you have established an XYZ Control point that aligns the
stereo model to the MOLA tracks at a level that meets your needs.

<a name="\*\*restoreoriginala-priorisupportfiles"></a>

### 20.6.1\. \*\*Restore Original (A-Priori) Support Files

1.  Open Windows Explorer. Navigate to
    `D:\\DATA\\<ProjectName>\\<ProjectName_Original`, select all
    the files in the folder, and Copy them.

    ![](media/image275.png)

2.  Move up one folder so you are now in `D:\\DATA\\<ProjectName>`,
    and paste the files.

    ![](media/image276.png)

3.  In the pop-up window, check the box in the lower left corner to “do
    this for the next 3 conflicts”, then select `Copy and Replace`.

    ![](media/image277.png)

4.  Close the Windows Explorer window.

<a name="\*\*bundleadjust"></a>

### 20.6.2\. \*\*Bundle Adjust

1.  From the SOCET SET menu bar, select `Preparation > Multi-Sensor
    Triangulation`

    ![](media/image278.png)

2.  In the Automated Triangulation window, press `Solve`. (Note that
    `<ProjectName>_Abs_XYZ_Ctrl` was automatically loaded.)

    ![](media/image279.png)

3.  Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image280.png)

4.  Press `Start` in the `Simultaneous Solve` window.

    ![](media/image281.png)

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

    ![](media/image282.png)

6.  Press `Yes` on the Done pop-up window.

    ![](media/image283.png)

7.  Press `Close` on the Simultaneous Solve window.

    ![](media/image284.png)

<a name="\*\*re-loadimages"></a>

### 20.6.3\. \*\*Re-Load Images

It is necessary to Re-Load the images in order to view the stereo images
with the results of the horizontal adjustment.

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](media/image285.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](media/image286.png)

3. Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image287.png)

4.  Press `Load`.

	![](media/image288.png)

5.   Press `Close`.

	![](media/image289.png)

<a name="\*\*evaluatehorizontalshiftofstereomodel"></a>

### 20.6.4\. \*\*Evaluate Horizontal Shift of Stereo Model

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

          ![](media/image290.png)

      2. Select `File > Exit` on the Coordinate Measurement window.

        ![](media/image291.png)

      3. Select `File > Exit` on the Feature Extraction window.

        ![](media/image292.png)

      4. **GO TO 19.7 Update Vertical (Z) Control.**

<a name="\*\*re-positioncurrenthorizontalcontrolpoint"></a>

### 20.6.5\. \*\*Re-Position Current Horizontal Control Point

1.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](media/image293.png)

2.  Use the Scroll Bar to the right of the point list, and scroll to the
    bottom of the list. Click on the Point ID of the XYZ Control point
    to select it. (IPM will move the stereo display to the
    measured point.)

    ![](media/image294.png)

3.  Un-check the boxes in the `Measured` field for both images. (This
    will also unlock both images so that point can be measure at
    another location.)

    ![](media/image295.png)

4.  Place the extraction cursor on the new location/feature in the
    stereo model you want to correlate with the selected track point.
    (Make sure the extraction cursor is also on the ground.)

5.  In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image296.png)

6.  Refine the parallax removal (at ground level) by moving Right
    image only. In other words, put the dot on the ground.

7.  Press `Sample` on the IPM window to collect the point measurement.

    ![](media/image297.png)

8.  Press `Save` on the IPM window to write the measurement to disk.
    Then press `Close`.

    ![](media/image298.png)

9.  Select `File > Exit` on the Automated Triangulation window.

    ![](media/image299.png)

10. **GO TO 19.6.1 \*\*Restore Original (A-Priori) Support Files,
    and reiterate.**

<a name="\*\*selectdifferenthorizontalcontrolpoint"></a>

### 20.6.6\. \*\*Select Different Horizontal Control Point

1.  Close the Move To Point window (but keep the Coordinate Measurement
    tool running.)

    ![](media/image300.png)

2.  Roam the stereo model and visually correlate a distinguishable trend
    in one of the MOLA tracks (e.g., the tracks going over mound), with
    a distinguishable feature in the stereo model (e.g., a mound).
    Zoom-In and Zoom-Out during the search for these features.

3.  In the identified trend, choose a single MOLA track point to “tie”
    to a distinguishable correlated feature in the stereo model.

4.  Press the `On-Line` icon on the Feature Extraction window. This will
    give control of the extraction cursor back to the Feature
    Extraction Tool.

    ![](media/image301.png)

    Note: Interactive Point Measurement (IPM) takes automatic control of
    the extraction cursor and IPM cannot be running when we use the
    Feature Extraction tool. If IPM is running, you must exit it before
    returning to the Feature Extraction tool. There is no conflict if
    the main Automated Triangulation window remains open.

5.  Move the extraction cursor close to the MOLA Track point of interest
    (i.e., one that is correlated with a feature in the stereo model.)
    Zoom to 1:1 and refine the placement of the extraction cursor
    if needed.

    ![](media/image302.png)

6.  Press the Left Mouse button on the TopoMouse to select the
    track point.

    ![](media/image303.png)

    The extraction cursor will jump to the MOLA Track point, and the
    selected track point will be displayed as white.

    ![](media/image304.png)

7.  **DO NOT MOVE THE TOPOMOUSE**. (If you think you moved it, re-select
    the track point before proceeding.) On the Coordinate Measurement
    window, select Capture Point. This will record the longitude,
    latitude and elevation of the selected MOLA track point in the
    report section of the Coordinate Measurement window.

    ![](media/image305.png)

8.  On the Coordinate Measurement Tool window, select `Options >
    Move To Point`.

    ![](media/image306.png)

    The Move To Point window will appear, populated with the coordinates
    of the MOLA Track point.

    ![](media/image307.png)

9.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](media/image308.png)

10. Use the Scroll Bar to the right of the point list, and scroll to the
    bottom of the list. Click on the Point ID of the XYZ Control point
    to select it. (IPM will move the stereo display to the
    measured point.)

    ![](media/image309.png)

11. From the Move To Point window, copy the Longitude, Latitude and
    Elevation coordinates, and Paste them into the Coordinates fields
    for the XYZ point. Make sure not to leave behind any negative signs.
    (Alternatively, you can copy the captured coordinates listed in the
    Coordinate Measurement window.)

    ![](media/image310.png)

12. Un-check the boxes in the `Measured` field for both images. (This
    will also unlock both images so that point can be measure at
    another location.)

    ![](media/image311.png)

13. On the Move To Point window, press `Move To Point`. This will move
    the extraction cursor to the location of the selected MOLA
    Track point. (The selected track point will still be colored white.)

    ![](media/image312.png)

14. Place the extraction cursor on the feature in the stereo model you
    want to correlate with the selected track point. (Make sure the
    extraction cursor is also on the ground.)

15. In the IPM window, lock the Left image by checking its Lock box.

    ![](media/image313.png)

16. Refine the parallax removal (at ground level) by moving Right
    image only. In other words, put the dot on the ground.

17. Press `Sample` on the IPM window to collect the point measurement.

    ![](media/image314.png)

18. Press `Save` on the IPM window to write the measurement to disk.
    Then press “Close”.

    ![](media/image315.png)

19. Select `File > Exit` on the Automated Triangulation window.

    ![](media/image316.png)


20. **GO TO 19.6.1 \*\*Restore Original (A-Priori) Support Files,
    and reiterate.**

<a name="updateverticalzcontrol"></a>

## 20.7\. Update Vertical (Z) Control

Because we have shifted the stereo model horizontally, we must correct
the elevation estimates of the Z Control points.

1.  From the SOCET SET menu bar, select `USGS Tools > Add
    Vertical Control`.

    ![](media/image317.png)

2.  If the project file listed in the Project File field is correct,
    check the box next to the Project File field to confirm it.
    Otherwise, press the `Project File…` button to bring up the list of
    project files, and select `<ProjectName>.prj` from the list.

    ![](media/image318.png)

3.  Press `ATF File…`. (We must select the current ATF file.)

	![](media/image319.png)

4.  In the Open window, select `<ProjectName>_Abs_XYZ_Ctrl`, and then press `Open`.

	![](media/image320.png)

5.  The input Grid File should be `<ProjectName>_mola.asc` located
    in the `MOLA_DEM` folder. Either confirm the “Grid File” listed is
    correct by checking its check box, or press the `Grid File…`
    button to
    select `D:\\DATA\\<ProjectName>\\MOLA_DEM\\<ProjectName>_mola.asc`.

	![](media/image321.png)

6.  The input Track File should be `<ProjectName>.tab` located in
    the `MOLA_TRACKS` folder. Either confirm the `Track File` listed is
    correct by checking its check box, or press the `Track File…` button
    to
    select `D:\\DATA\\<ProjectName>\\MOLA_TRACKS\\<ProjectName>.tab`.

    ![](media/image322.png)

7.  Press `Execute`. (If the Execute button is not activated please
    check the confirmation checkboxes.)

    ![](media/image323.png)

8.  Close the GUI via the close icon.

    ![](media/image324.png)

<a name="restoreoriginala-priorisupportfiles-1"></a>

## 20.8\. Restore Original (A-priori) Support Files


1.  Open Windows Explorer. Navigate to
    `D:\\DATA\\<ProjectName>\\<ProjectName_Original`, select all
    the files in the folder, and Copy them.

    ![](media/image325.png)

2.  Move up one folder so you are now in `D:\\DATA\\<ProjectName>`,
    and paste the files.

    ![](media/image326.png)

3.  In the pop-up window, check the box in the lower left corner to “do
    this for the next 3 conflicts”, then select `Copy and Replace`.

    ![](media/image327.png)

4.  Close the Windows Explorer window.

<a name="finalbundleadjustment"></a>

## 20.9\. Final Bundle Adjustment


1.  From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image328.png)

2.  In the Automated Triangulation window, press `Solve`.

    ![](media/image329.png)

3.  Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image330.png)

4.  Press `Start` in the `Simultaneous Solve` window.

    ![](media/image331.png)

5.  Once the adjustment is completed, evaluate the errors in
    the adjustment.

    **An acceptable solution has (1) an Image (pixels) RMS of \~0.6 or
    less, and (2)** **no individual point measurement has an error
    greater than 2 pixels**.

    Press `Results` button in the Simultaneous Solve window to review
    error of individual point measurements

    ![](media/image332.png)

6.  Points in the Residuals window are grouped by Type, and
    automatically sorted from highest to lowest residual within each
    Type category. The Line and Sample fields list the point measurement
    errors in pixels. In the Absolute Orientation procedure, there is a
    mix of Z-Control and XYZ-Control points, so scroll through the list
    to each section looking for unacceptable point measurement errors.

    ![](media/image333.png)

    ![](media/image334.png)

7.  **If points have pixel errors greater than 2.0 pixels, GO TO: 19.10
    Point Weights Refinement. Otherwise, continue to next step.**

8.  If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, then Press `Close` on the
    Multi-Sensor Triangulation Residuals window.

    ![](media/image335.png)

9.  Press `Save` on the Simultaneous Solve window.

    ![](media/image336.png)

10. Press `Yes` on the Done pop-up window.

    ![](media/image337.png)

11. Press `Close` on the Simultaneous Solve window.

    ![](media/image338.png)

12. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image339.png)

    Absolute Orientation is now complete!

13. **SKIP: 19.10 Point Weights Refinement *and* 19.11 Point
    Re-Measurement Process, GO TO: 19.12 Re-Load Images.**

<a name="pointweightsrefinement-1"></a>

## 20.10\. Point Weights Refinement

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

    ![](media/image340.png)

2.  Press `Close` on the Simultaneous Solve window. (Do not
    press `Save`.)

    ![](media/image341.png)

3.  Press `No` to Saving Files in the Done pop-up window.

    ![](media/image342.png)

4.  Press `Interactive Point Measurement` on the Automated
    Triangulation window.

    ![](media/image343.png)

5.  For each point recorded on your list:

    a.  Use the Scroll Bar to the right of the point list, and scroll to
        the point. Click on the point’s Point ID to select it.

       ![](media/image344.png)

    b.  IPM will move the stereo display to the point. Look at the
        measurement in stereo. If the point is on a slope, the
        Weight/Accuracy assigned to the Z coordinate may be too tight.
        We suggest you **increase the accuracy by approximately a factor
        of 2: double click in the Accuracy field for Z, delete the old
        value and type in the new value, then press the enter key.**

       ![](media/image345.png)

6.  When you are done updating Accuracy values, press `Save` then
    `Close` on the IPM window.

    ![](media/image346.png)

7.  Press `Solve` on the Automated Triangulation window.

    ![](media/image347.png)

8.  Press `Start` on the Simultaneous Solve window.

    ![](media/image348.png)

9.  Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](media/image349.png)

10. **If the solution continues to have points with larger than 2 pixel
    errors, the problem may be a bad measurement(s), so GO TO 19.11
    Point Re-Measurement Process. Otherwise, continue to next step.**

11. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, we will exit Multi-Sensor
    Triangulation, and re-enter it in order to refresh the values stored
    in computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](media/image350.png)

12. Press `Close` on the Simultaneous Solve window. (Do Not
    Press `Save`.)

    ![](media/image351.png)

13. Press `No` to Saving Files in the Done pop-up window.

    ![](media/image352.png)

14. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image353.png)

15. Re-enter MST: From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/imag354.png)

16. Press `Solve` on the Automatic Triangulation window.

    ![](media/image355.png)

17. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image356.png)

18. Press `Start` on the Simultaneous Solve window.

    ![](media/image357.png)

19. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](media/image358.png)

20. Press `Yes` on the Done pop-up window.

    ![](media/image359.png)

21. Press `Close` on the Simultaneous Solve window.

    ![](media/image360.png)

22. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image361.png)

    Absolute Orientation is now complete!

23. **SKIP: 19.11 Point Re-Measurement Process, GO TO: 19.12
    Re-Load Images.**

<a name="pointre-measurementprocess-2"></a>

## 20.11\. Point Re-Measurement Process

*Continuing from 19.10 Point Weights Refinement…*

1.  On the `Multi-Sensor Triangulation Residuals` window, Left-Click on
    the Point ID(s) of the points to re-measure. (Hold the Control Key
    down to select multiple points.) Then press `Re-measure Point(s)…`.
    The re-measure point window will now open with the points selected.

    ![](media/image362.png)

2.  Left-Click on the point to re-measure. The View 1 (stereo display)
    window will display the current point measurement.

    ![](media/image363.png)

3.  Un-check the Measured box for the Right image only, to
    remove parallax.

	> NOTE: Relocating the point is not advised because an elevation estimate is associated with the point.

	![](media/image364.png)

4.  Clear the parallax by moving the Right image only (i.e., put the dot
    on the ground).

5.  Press `Sample` to collect the point measurement.

    ![](media/image365.png)

6.  Press `Save` to write the measurement to disk.

    ![](media/image366.png)

7.  Repeat re-measurement process for remaining points in the list. (Go
    back to step 2.)

8.  Press `Close` after all points in the list are re-measured.

    ![](media/image367.png)

9.  Press `Close` on the Multi-Sensor Triangulation Residuals window.

    ![](media/image368.png)

10. Press `Start` on the Simultaneous Solve window.

    ![](media/image369.png)

11. Press `Residuals` on the Simultaneous Solve window and make sure no
    individual point has an error greater than 2 pixels.

    ![](media/image370.png)

12. If there are points with larger than 2 pixel errors, repeat the
    19.11 Point Re-Measurement Process from step 1.

13. If the image RMS is < \~0.6 pixels, and the maximum point
    measurement error is < 2.0 pixels, we will exit Multi-Sensor
    Triangulation, and re-enter it in order to refresh the values stored
    in computer memory. First press `Close` on the Multi-Sensor
    Triangulation Residuals window.

    ![](media/image371.png)

14. Press `Close` on the Simultaneous Solve window. (Do not
    press `Save`.)

    ![](media/image372.png)

15. Press `No` to Saving Files in the Done pop-up window.

    ![](media/image373.png)

16. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image374.png)

17. Re-enter MST: From the SOCET SET menu bar, select `Preparation >
    Multi-Sensor Triangulation`.

    ![](media/image375.png)

18. Press `Solve` on the Automatic Triangulation window.

    ![](media/image376.png)

19. Press `Yes` on the pop-up to overwrite back up files.

    ![](media/image377.png)

20. Press `Start` on the Simultaneous Solve window.

    ![](media/image378.png)

21. If the Image (pixels) RMS is < \~0.6 pixels, Press `Save` on the
    Simultaneous Solve window.

    ![](media/image379.png)

22. Press `Yes` on the Done pop-up window.

    ![](media/image380.png)

23. Press `Close` on the Simultaneous Solve window.

    ![](media/image381.png)

24. Select `File > Exit` on the Automatic Triangulation window.

    ![](media/image382.png)

    Absolute Orientation is now complete!

<a name="re-loadimages-2"></a>

## 20.12\. Re-Load Images
 
After the Absolute Orientation is complete, it is necessary to re-Load the images in order to view them with the results of the adjustment.

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](media/image383.png)

2.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	![](media/image384.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image385.png)

4.  Press `Load`.

	![](media/image386.png)

5.  Press `Close`.

	![](media/image387.png)

<a name="backupabsoluteorientationresults"></a>

## 20.13\. Backup Absolute Orientation Results

1.  From the SOCET SET menu bar, select `USGS Tools >
    Backup Orientation`.

    ![](media/image388.png)

2.  **Make sure the current project name is listed in the Project field.
    If not, press “Project” to select the current project, then
    press “OK”.** (Otherwise the backup will be made in, and for, the
    wrong project!)

    ![](media/image389.png)

3.  Replace `Backup_0` with `Absolute_XYZ_Control` in the Local
    folder name field. The backup folder will be
    named `<ProjectName>_Absolute_XYZ_Control`.

    ![](media/image390.png)

4.  Press `Backup`.

    ![](media/image391.png)<a name="epipolarpair-wiserectifycontrolledimages"></a>

# 21\. Epipolar (Pair-Wise) Rectify Controlled Images

Epipolar rectification is used to enhance or enable stereo visualization
of a stereo image pair. This rectification process: rotates the images
so the epipolar (e.g., X-parallax) direction is horizontal, and scales
the images to a common resolution.

Generally, SOCET SET can handle epipolar rectification on-the-fly (also
referred to as Pairwise Rectification in the SOCET SET user’s manual).
Although on-the-fly rectification works for viewing
pushbroom/linescanner stereo images, it is unreliable when automatically
generating a DTM. Therefore, we need to generate epipolar (pair-wise)
rectified images of the stereo pair and supply them to NGATE (Next
Generation Automatic Terrain Extraction) and AATE (Adaptive Automatic
Terrain Extraction).

<a name="loadcontrolledimages"></a>

##21.1\. Load Controlled Images

Load the images to insure the stereo display is using the final
controlled solution of the images.

1.  From the SOCET SET menu bar, select `File > Load Images`

	![](media/image392.png)

1.  In the Image Loader window, select the Left and Right Image to
    display by clicking on the image id in the Left and Right panels.
    (Selected images will be highlighted.)

	 ![](media/image393.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image394.png)

4.  Press `Load`.

	![](media/image395.png)

5.  Press `Close`.

	![](media/image396.png)

<a name="generateepipolarrectifiedimages"></a>

## 21.2\. Generate Epipolar Rectified Images

1.   From the SOCET SET menu bar, select `Preparation >
    Resample > Rectification > Pair-Wise`.

    ![](media/image397.png)

2.  In the Pairwise Rectification window, verify the Output Image
    section is correct. Then press `Start`.

    SOCET SET will automatically populate this GUI based on the stereo
    pair loaded. Just make sure the Output Image Location is correct.
    The output image names are based are the left and Right images
    loaded, and will have `_l` and `_r` appended.

    ![](media/image398.png)

3.  Upon completion, Select `File > Exit` in the Pairwise
    Rectification window

    ![](media/image399.png)
<a name="generatedtm"></a>

# 22\. Generate DTM

For HiRISE, both NGATE and AATE are used to generate a one meter post
DTM. In stereo pairs with substantial relief, and when the stereo images
are controlled to the MOLA (either from the Vertical Adjustment or the
Absolute Orientation), we use the MOLA DTM as a seed file. This closer
approximation to ground-truth greatly increases success of the matcher.
In stereo pairs of flat terrain, seeding with MOLA is not necessary.

<a name="loadepipolarrectifiedimages"></a>

## 22.1\. Load Epipolar Rectified Images

1.  From the SOCET SET menu bar, select `File > Load Images`.

	![](media/image400.png)

2.  In the Image Loader window, select `<image1>_l` for the Left
    image, and `<image1>_r` for the Right Image.

	![](media/image401.png)

3.  Under `View Control Panel` settings: Ensure that `View = 1` and that
    `Load Point` is selected.

	![](media/image402.png)

4.  Press `Load`.

	![](media/image403.png)

5.  Press `Close`.

	![](media/image404.png)

<a name="nextgenerationautomaticextractionngate"></a>

## 22.2\. Next Generation Automatic Extraction (NGATE)

From the SOCET SET menu bar, select `Extraction > Terrain >
Next Generation Automatic Extraction`.

![](media/image405.png)

<a name="createanewdtm"></a>

### 22.2.1\. Create a New DTM

1.  In the NGATE window, select `File > Create DTM`. (This will
    bring up the Create DTM window.)

    ![](media/image406.png)

2.  In the Create DTM window, press the box next to the DTM field.

    ![](media/image407.png)

3.  In the Select a DTM window, hand enter the name of the DTM to be
    created as `<ProjectName>_NGATE_1m`. Then press `OK`.

    ![](media/image408.png)

<a name="imagestab"></a>

### 22.2.2\. Images Tab


1.  In the Create DTM window: Stay in the Images Tab.

    ![](media/image409.png)

2.  Under Edit Images, select the epipolar rectified images in the
    `Available` list and move them to `Selected` list via the
    arrow button. (The epipolar rectified images have `_l` and `_r`
    appended to the image name.)

    ![](media/image410.png)

<a name="dtmpropertiestab"></a>

### 22.2.3\. DTM Properties Tab

1.  In the Create DTM window: Press the `DTM Properties` tab.

    ![](media/image411.png)

2.  Set the X Spacing and Y Spacing to 1.0: Double click in the spacing
    fields, enter 1.0, and press the enter key.

    ![](media/image412.png)

3.  Press `Draw Polygon` to define the DTM Boundary.

    ![](media/image413.png)

4.  A Draw polygon window will pop-up on the stereo monitor. Move the
    window over to the console monitor.

    ![](media/image414.png)

5.  Draw the polygon as follows:

    a.  Use the TopoMouse to define the polygon:
      
      The Left Mouse button measures/samples points.
      The Right mouse button closes the polygon.

      > Note: the first point of the polygon will display ONLY after a
        second point is measured.

      ![](media/image415.png)

    b.  Make sure each DTM Boundary point is on the ground.

    c.  For stereo pairs of flat terrain, 4 corner points plus 2 points
        halfway down in the flight direction will suffice.

    d.  For stereo pairs of steep terrain, measure a DTM Boundary point
        at ‘major’ min/max elevations (i.e., at the rim of a large
        crater, at the crater bottom, etc.)

    e.  Establish the boundary within the stereo coverage by
        \~50 pixels. To estimate this distance:

      i.  Bring up the Cursor Editor (under Preferences), and change
            the Cursor size to 17.

      ii. Move to where you want to place a boundary point.

      iii. Set the image Zoom to 4:1.

      iv. Aligned the cursor with the edge of the stereo coverage,
            then sample/measure the point.

<a name="ngatepropertiestab"></a>

### 22.2.4\. NGATE Properties Tab

1.  Press the `NGATE Properties` tab.

    ![](media/image416.png)

2.  Press `Strategies…` to bring up the list of available
    NGATE strategies.

    ![](media/image417.png)

3.  In the NGATE Strategies window, select `ngate_HIRISE.strategy` in the
    `Available` list and move it to `Selected` list via the
    arrow button. Then press `Close`.

    ![](media/image418.png)

<a name="seeddtmtab"></a>

### 22.2.5\. Seed DTM Tab

1.  Press the `Seed DTM` tab.

    ![](media/image419.png)

2.  Select `<ProjectName>_mola.dth` in the `Available` list and
    move it to “Selected” list via the arrow button.

    ![](media/image420.png)

3.  An error message will pop-up to change the `AUTOMATIC_RSET` value.
    Press `OK`.

    ![](media/image421.png)

4.  Left-Click on the down arrow next to the Automatic option to display
    a drop-down box of options and select `RSET64`.

    ![](media/image422.png)

5.  Finally, press `Save` to write an initialized DTM to disk. The
    Create DTM window will automatically close.

    ![](media/image423.png)

<a name="runngate"></a>

### 22.2.6\. Run NGATE

> NOTE: NGATE will take hours to run when extracting a DTM of the
        entire HiRISE stereo model. **For Guest Facility Users, or
        others, doing production work, see Appendix: A 5.2 NGATE and
        AATE Batch Processing** for how to run NGATE in batch.

1.  Press `Start` on the NGATE window.

    ![](media/image424.png)

2.  Upon completion of NGATE, select `File > Exit`.

    ![](media/image425.png)

<a name="convertngatedtmtoaateformat"></a>

## 22.3\. Convert NGATE DTM to AATE format

<a name="copy/savengatedtmusinginteractiveterraineditite"></a>

### 22.3.1\. Copy/Save NGATE DTM using Interactive Terrain Edit (ITE)


1.  From the SOCET SET menu bar, select `Extraction > Terrain >
    Interactive Edit`.

    ![](media/image426.png)

2.  Open the newly created NGATE DTM:

    a.  Press the `Open DTM` icon in the ITE window to bring up the
        selection window.

       ![](media/image427.png)

    b.  Select `<ProjectName_NGATE_1m` from the DTM list. Then
        press `OK`.

       ![](media/image428.png)

3.  On the ITE window, Select File > Save DTM As…`.

    ![](media/image429.png)

4.  In the selection window, hand enter the name of the output DTM
    as `<ProjectName>_AATE_onepassAfterNGATE_1m`. Then
    press `OK`.

    ![](media/image430.png)

5.  On the ITE window, select `File > Exit`.

    ![](media/image431.png)

<a name="updateaateheaderfile"></a>

### 22.3.2\. Update AATE Header File

Edit `<ProjectName>_AATE_onepassAfterNGATE_1m.dth` to convert it
to AATE format. (This is the DTM header file, located in the project’s
data folder/directory.)

1.  Bring up Windows/File Explorer.

2.  Navigate to `D:\\DATA\\<ProjectName>`. Right-Click on
    `<ProjectName>_AATE_onepassAfterNGATE_1m.dth` and select a
    text editor. At USGS, use SciTE editor.

    ![](media/image432.png)

3.  Make the following Edits:

    a.  Set `ATE_METHOD` to `ADAPTIVE`.

    b.  Delete `ATE_STRATEGIES` line.

    c.  Delete `ATE_SEED_DTMs` line.

    d.  Set `MATCH_OPTION` to `DOUBLE_MATCH`.

	![](media/image433.png)

4.  Select `File > Save`.

    ![](media/image434.png)

5.  Select `File > Exit`.

    ![](media/image435.png)

6.  Close the Windows/File Explorer window.

<a name="replacestrategyfileforaate"></a>

## 22.4\. Replace strategy file for AATE

Replace `adapt.strat` with `adapt.strat.onepassAfterNGATE.strat` in the
`<install_path>\\internal_dbs\\DTM_STRATEGY` folder:

1.  Bring up a Windows Explorer window.

2.  Navigate to `C:\\SocetSet_5.6.0\\internal_dbs\\DTM_STRATEGY`.

3.  Right-Click on `adapt.strat` and select `Delete`.

    ![](media/image436.png)

4.  Right-Click on `adapt.strat.onepassAfterNGATE.strat` and
    select `Copy`.

    ![](media/image437.png)

5.  Right-Click within the folder and select `Paste`.

    ![](media/image438.png)

6.  Right-Click on `adapt.strat` – Copy.onepassAfterNGATE and
    select `Rename`.

    ![](media/image439.png)

7.  Rename the file `adapt.strat`.

    ![](media/image440.png)

8.  Confirm change in extension (press `Yes`).

    ![](media/image441.png)

9.  Close Windows/File Explorer window.

<a name="adaptiveautomaticterrainextractionaate"></a>

## 22.5\. Adaptive Automatic Terrain Extraction (AATE)

From the SOCET SET menu bar, select `Extraction > Terrain >
Automatic Extraction`.

![](media/image442.png)

<a name="loadngatedtmforaateprocess"></a>

###22.5.1\. Load NGATE DTM for AATE process

1.  From the AATE window, select `File > Open DTM…`.

    ![](media/image443.png)

2.  Select `<ProjectName>_AATE_onepassAfterNGATE_1m` in the
    selection window. Then press `OK`.

    ![](media/image444.png)

<a name="runaate"></a>

### 22.5.2\. Run AATE

>NOTE: AATE can take approximately one to two hours to run when
using the “onepassAfterNGATE” strategy. **For Guest Facility
    Users, or others, doing production work, see Appendix: A 5.2
    NGATE and AATE Batch Processing** for how to run AATE in
    batch**.**


1.  Press `Start` on the AATE window.

    ![](media/image445.png)

2.  Upon completion of AATE, select `File > Exit`.

    ![](media/image446.png)<a name="editdtm"></a>

#23\. Edit DTM

Use Interactive Terrain Edit (ITE) to display and edit DTMs. ITE
provides post (point), geomorphic (line), and area editing tools. The Post Editor allows post-by-post review and edit. It is used for detailed editing of small areas. The Area Editor changes all posts within an area delineated by a polygon. It is used for smoothing, plane fill, interpolation, etc. The Geomorphic editor forces a DTM to conform to breaklines such as ridges and drains, that you draw.

The scope of this section is not to show how to use all the tools, but to suggest a few that we find most useful. What follows is our training guide for ITE. It is self-contained and steps you through loading a project, loading images, stereo display options needed for editing, setting graphical display and cursor preferences, ITE options and tips, and a FAQ section.

<a name="loadingaproject"></a>

## 23.1\. Loading a Project

* Start SOCET SET.
* Open a current project: `SOCET SET > File > Load Project`
* Select the project from the window
	
	![](media/image447.png)

* Open the Image Loader Window: SOCET SET > “File” > “Load Images”

	![](media/image448.png)

The following window will appear. Select the Left and Right Images to display. Make sure that `Load Point` is selected at the bottom of the window, under `View Control Panel` settings. Use this interface to load the epipolar rectified Left and Right images into View 1.

![](media/image449.png)

<a name="setthestereodisplayplanarmonitorsettings"></a>

## 23.2\. Set the stereo display, planar monitor settings

Below is an example of the settings typically used for View 1 during an editing session. (These are on the View 1 window.) The standard settings for the planar monitor, stereo display are highlighted with an arrow.

<a name="startinteractiveterraineditite"></a>

## 23.3\. Start Interactive Terrain Edit (ITE)

* Open Interactive Terrain Edit (ITE): `SOCET SET > Extraction >
Terrain > Interactive Edit`

	![](media/image450.png)

* The following window will open.

	![](media/image451.png)

* Open or load the DTM with `File > Open`, or press the `open file`
icon


<a name="settinggraphicaldisplayoptions"></a>

## 23.4\. Setting graphical display options

Open the Graphic Display Preference window for ITE: `Select ITE > Options > Preferences` (see Method 1). A faster, alternate method
to open the Graphic Display Preference window is by clicking on the icon button toolbar along the top of the ITE Window.

<a name="method1:"></a>

### 23.4.1\. Method 1:

![](media/image454.png)

Press the `Setup DTM Graphics` Icon button (see Method 2)

<a name="method2:"></a>

### 23.4.2\. Method 2:

Shown below is the ITE Window toolbar.

Select the Icon shown below from the toolbar. This has the same effect as clicking on `ITE > Options > Preferences`

![](media/image455.png)

Shown below is the ITE Graphic Preferences window: The settings shown in this example are typical settings used for HiRISE DTM editing.

![](media/image456.png)

After setting your DTM graphic preferences, press the icon indicated
below to draw the graphics in View 1

![](media/image457.png)

<a name="settingcursorpreferences"></a>

## 23.5\. Setting cursor preferences

To assist in setting editing preferences, open the Cursor preference
window. Select `SOCET > Preferences > Cursor/Graticule Editor`.
Use this to save or load a cursor editor style. While editing a DTM
using ITE, the cursor style keeps resetting to the default cursor style which may not be an individual user’s preferred cursor style. After setting the cursor editor style options, use File > Save Cursor to save your own style, and use File > Load to open a previously save cursor editor style.

![](media/image458.png)

Below is an example of a desktop, with SOCET SET/Interactive Terrain
Edit initiated, and other options and preferences discussed above
available.

![](media/image459.png)

<a name="socetsetinteractiveterrainediting"></a>

##23.6\. SOCET SET Interactive Terrain Editing

***Post Editing*** – Use this editing function when you want to adjust the elevation of the individual posts. Beware – this is a time-consuming editing choice, but it allows for high accuracy in setting individual post elevation.

Press the icon indicated below from the ITE Toolbar

![](media/image460.png)

The following window will open

![](media/image461.png) For this editor, change the graphic display Mode  (under the Preferences window) to Dots, Icons, or Editable Contours & Dots – in other words, a graphical display in which you can identify the individual posts.  Click on “Grab Post” to snap to the post you want to adjust.  Use the cursor arrows to move from post to post.  To release the post, click again on “GRAB POST” and the cursor will release the post.  Be sure to intermittently toggle the graphical display between Off/Limited at View 1 to verify that you are “on the ground”.  You can also use the “snap to ground” button on the cursor to quickly move the post to ground.  Visually verify that the post was moved to ground.  Don’t just rely on the software.

***Area Editing*** – Use this editing feature to adjust the elevation for a group of posts. There are many available functions within this edit feature. Below are 3 of the most commonly used.

Press the icon indicated below from the ITE Toolbar: Using the
TopoMouse, draw a polygon around the area to be edited.

![](media/image461.png) 

![](media/image462.png) 

This area editor is great for spikes (where one or more posts are obviously off of the ground and the surrounding posts are generally on the ground).  Just draw a polygon around the spike and the software will interpolate the elevation of the posts inside the polygon from those directly outside of the polygon.  However, this editor rarely works against the outer edge of the DTM.

![](media/image463.png) Use this area editor whenever a general smoothing of an area of post elevations is desired.  It works well when the posts are generally close to the ground, but there is artificial noise.  Use the “Redo” button for as many repetitions as desired.  This is a good follow up to an “Interpolate_1st_order” area edit.  However, if your post are “off the ground” to begin with, this area editor isn’t the best choice.

![](media/image464.png) This is a great area editor when it works.  It systematically moves through each post within the delineated polygon and snaps it to ground. Beware! Save your edits prior to using this editor, because you cannot undo your edits – sometimes spikes are introduced!  Only use this for small area edits.  ITE will crash if you draw a polygon that is too large.

***Geomorphic Editing*** – Use this editing feature to adjust the
elevation for a group of posts along ridgelines, within depressions, and along slopes. It also works within crater walls and along the crater rim. With this editor, you are essentially drawing a line along the face of a feature with the goal of changing the elevation of posts within a defined (interpolation) distance on either side of the line.

![](media/image465.png)

Press the icon indicated below from the ITE
Toolbar:

![](media/image466.png) The most commonly used Algorithm with this editor is “Uniform Slope”.  Set the “Interpolation Distance” by first estimating the distance based on the resolution of the DTM to be edited (For HiRISE DTMs use 1 – 5 M, MER MI DTMs require a much smaller distance).  Then, using trial-and-error, find the best distance for the type of feature that you are editing.  Generally, along the sides of slopes, a greater Interpolation Distance works well, while along a crest or ridge line, a narrower, or smaller distance is used.  Be sure to toggle between Limited/Off for the graphics display to make sure that the posts (as displayed by contours) are on the ground.

***UNDO*** The button indicated below allows one “undo” following the execution of any edit except the “Snap\_to\_ground” area edit. Use this if any edit function produces unexpected and undesired results! But remember that you can only “back-up” once.

![](media/image467.png)

***Editing Using a Triangulated Irregular Network (TIN)*** A special
editing function is accessed by clicking on the indicated icon. This
edit feature allows the user to use TIN tools to edit a delineated
area within a DTM/GRID. Remember that the DTMs normally produced for
editing are in a GRID format, meaning that the posts are in a
regularly spaced grid pattern. A TIN is an irregularly spaced
framework of posts. Unique editing tools are available once a defined area is temporarily converted into a TIN. Use this edit feature for terrain that is complicated and requires high DTM accuracy.

![](media/image468.png) TIN editing mouse button functions to remember:
Toggle cursor and delineate a polygon (left mouse button).
Accept polygon (right mouse button) to start the area tool.
Pick/Move Post = Left mouse button
Delete Post = Middle mouse button
New Post = Right mouse button

The first step is to click the highlighted icon. The following window will open. Draw a polygon around an area to be edited, as requested.

![](media/image470.png)

Once the delineated area has been converted into a TIN, the other edit functions describe above are available for use. Post editing is
especially useful here. One option is to set the DTM graphic preferences to a mesh to see the posts and TIN structure easily. TIN based editing functions are flexible and powerful.

<a name="faq"></a>

##23.7\. FAQ
1. What should I do when it appears that the edit function I have
selected isn’t doing anything?

	First make sure that you closed the edit polygon (area edits) or
completed your line drawn (geomorphic editor). Then make sure that the edit settings are reasonable for the DTM you are currently working on. Is the Interpolation Distance defined in the geomorphic editing window entered correctly? If everything appears to be set up correctly, close the editor and re-open it. Sometimes ITE gets “stuck” and needs to be restarted.

2. I can’t get ITE to open. The Menu button for ITE is grayed out and nothing happens when I click it.

	Make sure that you have opened `Load Images`. From the `Load Images` window, correctly select both images, and press “Load”. ITE can’t be initialized without images loaded in View 1.<a name="generateorthorectifiedimages"></a>

# 24\. Generate Orthorectified Images

For HiRISE, it is useful to generate an orthoimage of each image in the
stereo pair at both (a) 1 m resolution, exactly matching the DTM, and
(b) 0.25 m resolution to preserve the maximum information in the images.

We use the controlled images (not the epipolar rectified images with `_r`
and `_l` extensions), *without enhancements*, as input for
orthorectification.

<a name="moveordeleteenhancementfiles"></a>

## 24.1\. Move or Delete Enhancement Files

1.  Make sure there are no image enhancement files associated with the
    input image in the project data directory before proceeding.
    Enhancement files are stored in the Project’s data folder
    (i.e., `D:\\DATA\\<ProjectName>`) and have an extension of .enh.
    
    a.  If there are enhancement files, delete them or move them
        somewhere else temporarily.

    b.  We do this because image brightness/contrast adjustments in the
        enhancement files will be applied to the orthorectified image
        upon creation. We are keeping track of the stretch to 8-bit when
        processing HiRISE images for SOCET SET import so that we can get
        back to radiometric values if needed. Appling an arbitrary
        stretch through enhancement files will defeat this purpose.


<a name="runcalcorthoboundary"></a>

## 24.2\. Run Calc Ortho Boundary

So that a 1:1 correspondence between the DTM and the 1 m orthoimages is
maintained in software packages such as ISIS and Photoshop, we run “calc
Ortho Boundary” to calculate Lower Left and Upper Right georeferencing
corner coordinates to be used as input for orthophoto generation.

1.  From the SOCET SET menu bar, select `USGS Tools > Calc
    Ortho Boundary`.

    ![](media/image471.png)

2.  If the project file listed in the Project File field is correct,
    check the box next to the Project File field to confirm it.
    Otherwise, press the `Project File…` button to bring up the list of
    projects and select the project from the list.

    ![](media/image472.png)

3.  The path listed in the DEM Path field should be the path to the
    current project’s data folder. If the path is correct, check the box
    next to the DEM Path field to confirm it. Otherwise, press `DEM
    Path…`, and navigate to the project’s data folder to select it.

    ![](media/image473.png)

4.  Upon confirming the DEM Path, the available DTMs in the project will
    be listed. Select the final edited version of the DTM by clicking on
    its check box twice. Then press `Execute`.

    ![](media/image474.png)

5.  Close the Command Prompt Window that came up.

    ![](media/image475.png)

6.  The results of Calc Ortho Boundary is written to a log file in the
    project’s data folder. The log name is of the
    form `calcOrthoBdry_<the_input_DTM_name>.log`.

    ![](media/image476.png)

<a name="orthophotogeneration"></a>

## 24.3\. Orthophoto Generation

> Note: Generation of 1 m orthoimages takes 1 to 2 hours. Generation of
> 0.25 m orthoimages can take up to 12 hours each. (These time estimates
> are based on the current processors configuration at the Planetary
> Photogrammetry Facility.) **For Guest Facility Users or Astrogeology
> staff, doing production work, see Appendix: A-5.3 Orthophoto
> GenerationBatch Processing for how to run Orthophoto in batch.**

From the SOCET SET menu bar, select `Products > Orthophoto
Generation`.

![](media/image477.png)

<a name="starttab"></a>

### 24.3.1\. Start Tab

1.  In the Start Tab, make sure Task is set to Orthphoto.

    ![](media/image478.png)

<a name="inputtab"></a>

### 24.3.2\. Input Tab

1.  Press the `Input` tab.

    ![](media/image479.png)

2.  Press the button next to the `Primary Image` field.

    ![](media/image480.png)

3.  In the pop-up window, select the image to orthorectify. Then
    press `OK`. Do not select the epipolar rectified images.

    ![](media/image481.png)

4.  Press the radio button for `Use DTM`. Then, from the list of
    `Available` DTMs, move the final (edited) DTM to the `Selected` list
    via the arrow button.

    ![](media/image482.png)

<a name="outputtab"></a>

### 24.3.3\. Output Tab

1.  Press the `Output` tab.

    ![](media/image483.png)

2.  Bring up a Windows/File Explorer window. Navigate to
    `D:\\DATA\\<ProjectName>` and open
    `calcOrthoBdry_<DTMname>.log` with a text editor.

    ![](media/image484.png)

3.  In the Output Boundary Section of the Orthophoto window:

    a.  Turn on radio button LL-UR in the Output Boundary section.

    b.  Then copy-and-paste the LL and UR coordinates from
        `calcOrthoBdry_<DTMname>.log` into the LL and UR boxes. Do
        not press “Update” after entering LL and UR coordinates.

	> Note: You only need to copy-and-paste the LL and UR coordinates
	  once…the values will hold for multiple orthophoto setups.

	![](media/image485.png)

4.   In the Output Options Section:

    a.  Change the default `Name` of the orthoimage from
        `<image>_o` to `<image>_1m_o` or
        `<image>_25cm_o`, as appropriate.

    b.  Make sure the `Location` is set to the project’s image location,

    c.  Use the drop down arrow to set `Format` to Vitec.

    > Note: We’ve had problems with TIFF-Tiled format when
        orthorectifying large images.

    d.  Type in the `GSD` (ground sample distance) of the desired
        resolution (e.g., 1 m or 0.25 m). Then press the enter key.

       	![](media/image486.png)

<a name="optionstab"></a>

### 24.3.4\. Options Tab


1.  Press the `Options` tab.

    ![](media/image487.png)

2.  In the Options Section:

    a.  Check the boxes for:

       i.  Create World File.

       ii. Create Ortho Info File.

       iii. Auto Minify.

    b.  Set the Background Color to Black: Click on box displaying
        background color to cycle through color options.

       ![](media/image488.png)

<a name="runorthophoto"></a>

### 24.3.5\. Run Orthophoto

1.  Press `Start` at the bottom of the Orthophoto window.

    ![](media/image489.png)

2.  **Go To 23.3.2 Orthophoto Generation, and repeat the steps for
    next orthoimage.**

3.  Close the Orthophoto Products window when all orthoimages
    are generated.<a name="exportdtmsandorthoimages"></a>

#25\. Export DTMs and Orthoimages

<a name="briefoverview"></a>

## 25.1\. Brief Overview

Exporting DTMs and Orthoimages is a two step process:

1.  First we run utilities/programs on the SOCET SET workstations to
    convert SOCET SET file formats to raw binary files and build
    corresponding ISIS3 scripts. All raw binary files and ISIS3 scripts
    are placed in
    folder `D:\\DATA\\<ProjectName>\\Output_Products`.

2.  Then we copy the entire
    `D:\\DATA\\<ProjectName>\\Output_Products` folder to an ISIS3
    processing machine, where the scripts are executed to generate the
    ISIS3 cubes.

<a name="exportdtms"></a>

## 25.2\. Export DTMs


1.  From the SOCET Set menu bar, select `USGS Tools > Exports > Export DEM to ISIS`.

    ![](media/image490.png)

2.  Press `Project File`.

    ![](media/image491.png)

3.  In the Open window, navigate to the main SOCET SET DATA folder
    (`D:\\DATA`), select file `<ProjectName>.prj`, and then
    press “Open”.

    ![](media/image492.png)

4.  Select DTM(s) to export. Either:

    a.  Press `Select All` if you wish to export all DTMs, or

    b.  Double click on the check box for each DTM you wish to export.

       ![](media/image493.png)

5.  Press `Execute`.

    ![](media/image494.png)

6.  A Command Prompt window will pop-up. Upon completion of the program,
    close the Command Prompt window.

	![](media/image495.png)

<a name="exportorthoimages"></a>

## 25.3\. Export Orthoimage(s)

1.  From the SOCET Set menu bar, select `USGS Tools > Exports >
    Export Orthos to ISIS`.

    ![](media/image496.png)

2.  Press `Project File`.

    ![](media/image497.png)

3.  In the Open window, navigate to the main SOCET SET DATA folder
    (D:\\DATA), select file <ProjectName>.prj, and then
    press `Open`.

    ![](media/image498.png)

4.  Select Orthoimages to export (these will have the \_o suffix):
    double click on the check box for each Orthoimage you wish
    to export.

    ![](media/image499.png)

5.  Press `Execute`.

    ![](media/image500.png)

6.  A Command Prompt window will pop-up. Upon completion of the program,
    close the Command Prompt window.

	![](media/image501.png)

<a name="transferfilestoisisprocessingmachine"></a>

## 25.4\. Transfer Files to ISIS Processing Machine

Using Windows/File Explorer, copy the
`<data_path>\\<ProjectName>\\Output_Products` folder to a
shared network drive. Place `Output_Products` in the `<ProjectName>`
working directory/folder on the ISIS machine.

<a name="filetransferforusgsastrogeologyguestfacilityusers"></a>

### 25.4.1\. File Transfer for USGS Astrogeology Guest Facility Users

1.  Bring up Windows Explorer and navigate
    to `D:\\DATA\\<ProjectName>`.

2.  Bring up a second Window Explorer window, and navigate
    to `Z:\\<ProjectName>`.

3.  Copy the entire `Output_Products` folder from
    `D:\\DATA\\<ProjectName>` to `Z:\\<ProjectName>`.

    ![](media/image502.png)

<a name="generateisis3cubes"></a>

## 25.5\. Generate ISIS3 Cubes

1.  Log onto the ISIS Processing (UNIX) Machine. For Guest Facility
    Users, log onto astrovm-guest (see 1 Guest Facility Log On Procedure
    for details.)

2.  In the Unix window, change directory into the
    `<ProjectName>/Output_Products` directory.

	*Unix Command for Guest Facility Users is:*

		$ cd <ProjectName>/Output_Products

	*Unix Command for Astro Employees is:*

		$ cd <path_to_ProjectName>/Output_Products

3.  Run dos2unix on the scripts to update linefeed/carriage-return
    differences between Windows and UNIX. Use the wildcard (\*) to
    update all scripts with one command, as follows:

		$ dos2unix \*.sh

4.  Run `setisis` to initiate ISIS, as follows:

		$ setisis isis3

5.  Use the source command to execute each script. Wildcarding does not
    work with source, so use awk to generate a script to source all the
    dem- and ortho-to-isis scripts “automatically. The commands are:

    	$ ls \*.sh | awk ‘{print “source”,\$1}’ > generate_cubes.script
		$ source generate\_cubes.script<a name="conversionofisis3cubetoarccompatibleformats"></a>

# 26\. Conversion of ISIS3 Cube to ARC Compatible Formats

<a name="coordinatesystemcompatibilityrequirementsforarcmap"></a>

## 26.1\. Coordinate System Compatibility Requirements for ArcMap

1.  **For Mars**: when working in a Geographic project, the native SOCET
    SET files are in the ographic latitude, +E longitude system. To use
    the most widely used coordinate system for Mars (East longitude and
    planetocentric latitude), use the standard ISIS3 cubes exported from
    SOCET SET (not the cubes with the `SS_` prefix)

2.  ArcMap expects positive East longitude coordinates, but some
    planetary bodies have positive West longitude definitions as per
    the IAU. The SOCET SET to ISIS export software maintains the IAU
    standards on longitude direction. To insure ArcMap 10+ will ingest
    both positive East or positive West defined cubes correctly, the
    `CENTER_LONGITUDE` on the ISIS cubes are set to 0.0.

    Geographic projects in SOCET SET produce Equi-Rectangular map
    projected DTMs and Orthoimages. For the Equi-Rectangular map
    projection, changing the `CENTER_LONGITUDE` value will not require a
    resampling of the DTMs and Orthoimages. It only translates the
    x-coordinates of the Equi-Rectangular map projection coordinates.

<a name="isis3cubescompatiblewitharcmap10+"></a>

## 26.2\. ISIS3 Cubes Compatible with ArcMap 10+

**The good news is that ArcMap version 10+ will directly load ISIS3
map-projected cubes, so conversion of file formats is no longer
required!**

<a name="conversiontogeotiff"></a>

## 26.3\. Conversion to GeoTiff

SOCET Set has an export tool to output DTMs and images as GeoTiff
images, however, it does not cover planetary images correctly (the
GeoTiff header out of SOCET SET is incomplete.)

To generate GeoTiff images and DTMs, start with the ISIS3 cube as input,
and run `hi_isis2geotiff.pl` as follows:

  1.  To convert an ortho image, enter the following on the command line:

	    $ hi_isis2geotiff.pl -ortho <ortho.cub>;

  2.  To convert a DTM, enter the following on the command line:

    	$ hi\_isis2geotiff.pl -dem <DTM.cub>

<a name="conversiontojp2"></a>

## 26.4\. Conversion to JP2

To convert ISIS3 Orthoimage (8 bit cube) to 8-bit JPEG 2000 file: only
one extension is allowed in the input cube name (this is a GDAL PCI Aux
format issue), so if two extensions exist e.g.,
`PSP_00XXXX_XXXX_1m_o.isis3.cub`, then

  1.  First rename the cube as follows:

		$ mv <image_id>_1m_o.isis3.cub <image_id>_1m_o_isis3.cub

  2.  Then run `isis3gdal_jp2.pl` as follows:

    	$ isis3gdal_jp2.pl <input>.cub <output>.jp2