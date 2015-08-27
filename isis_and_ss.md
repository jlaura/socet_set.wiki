#ISIS Machine and SOCET SET Workstation Interface for Guest Accounts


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

![](media/image3.png)