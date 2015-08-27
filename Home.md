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

## 2.2\. ISIS (UNIX) Processing Machine: `astrovm-guest`

1.  Open a PuTTY Session from the Windows Start Menu.

2.  When the PuTTY Configuration window opens, select astrovm-guest
    under “Saved Sessions” to select it. Next, press “Open”. Enter the
    password when prompted. The password is the same for Windows and
    UNIX Guest Facility accounts.

    Note that dpw-user\#@astrovm-guest under “Host Name” will reflect
    the same two digits as at the end of the igswzawg…number on
    each machine.
    
![](media/image2.png)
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

![](media/image8.png)
*Figure 2. hijitreg flat file imported into excel, and Regline
-Fromline calculated (see the red field)*

Evaluate the relative magnitude of the plot– not the absolute value of RegLine-FromLine, to determine the amount of jitter. Jitter that is less than 2 pixels is very workable, as in the example shown in Figure 3.

![](media/image9.emf)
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

<a name="startingsocetset"></a>

## 5.3\. Starting SOCET SET

The very first step is to locate the following icon on the Windows
Desktop. Double click on this icon to start SOCET SET, and wait until
all components are activated.

![](media/image11.png)

<a name="statusmessagewindow"></a>

## 5.4\. Status Message Window

The Status Message Window should come up automatically (usually in the
lower left corner of the console monitor.) This window captures status
messages and error messages issued by SOCET SET, and is helpful to have
open at all times.

![](media/image12.png)

If the Status Message window did not come up, do the following:

From the SOCET SET menu bar, select “Tools” &gt; “Status Message”.

![](media/image13.png)
