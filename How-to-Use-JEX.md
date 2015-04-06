## First time in JEX – Build up your profile

### JEX Data Structure

Here is an explanation of JEX Data structure. If you do not want to know it in detail, you can skip this section.
The organization of data by JEX goes like this... 
user profile > Repositories > Databases > Datasets > Entries > Objects.
Databases are simply folders of Datasets with some extra xml files that represent the database structure. 
Datasets are simply folders of Entries. 
Entries are simply folders of Objects. 
Objects are simply folders of raw data files (e.g., tiff image files) and a single small "arff" format text file that JEX uses to keep track of how to organize the raw data files in that folder (e.g., many tiff files that represent time-points from a timelapse). 
In this way, the files contained within an Object folder can be treated as an N-dimensional dataset. For example, a group of tiff files could be images that represent a mosaic of images taken in multiple colors, at multiple z-planes, at multiple times. The small .arff file keeps track of which images are for which location in the mosaic as well as which color, plane, and time. The number and name of dimensions of any Object is completely user defined in JEX.


### Getting Started

After you starting JEX, you will see the following manual:


1. Create a new User Profile
Click on “create a new user profile” 
Select where you want to save this new profile (e.g., your "Documents" folder)
Type in a name for it as the file name (e.g. Demo).
Click save.

With the user profile file created, we can now store information regarding what disks or servers you would like to use for storing JEX databases (e.g., any folder on a NAS device, external hardrive, or your PC). There will be a .jex file generated in the folder you select. These locations are remembered by this .jex file so you don't have to constantly relocate them each time you open JEX. These locations are termed JEX "Repositories". This is the highest level of organization of data.

2. Create a new Repository
After you click save new user profile, it will show the following window:



Click on “Add Repository”
Select the folder where you want JEX save all the databases, click on it.
(eg. I have created an empty folder called myJEX)

Click open.



If you want to delete a repository, click on the cross button

3. Create a new Database
Click on the icon that has a green plus sign. You will see the following window:


Type in a name for your new database.
Type in any information for this new database.
Type in a password if need.
Click on YES.

Now you have a new Database in your Repository.
Click on the icon on the left and it will lead you into JEX workplace of current database
You can see 7 tabs in the top center of the window. The general rule of thumb is to proceed through the "tabs" of JEX left to right in order (No. 1 to 7).
You are initially brought into JEX with tab “Datasets” active.

4. Create a new Dataset
Click on “Add Dataset” in the bottom center of the window. The following window will show up:

Type in a name for this new Dataset
Type in any notes of this new Dataset
A Dataset is a 2D array of Entries and is meant to represent something like a well-plate commonly used for cell culture (e.g., a 96-well plate consisting of 8 rows and 12 columns from which one could collect similar types of imaging data); however, feel free to organize your data as you see fit. Each Entry (or well of the well plate) generally will have the same types of objects (e.g., an N-dimensional image object of the image data obtained from that well and a resulting table of data resulting from it's analysis) but each object is unique to that Entry or well. Given each Entry contains data that is independent of data from adjacent Entries but data Objects within each Entry typically depend on one-another. Thus, multi-threading of data analysis is performed at the level of Entries (i.e., analysis of Entries is processed in parallel using the multiple processing cores of the host computer while operations within each Entry are processed linearly/sequentially).
Long story short, you create a Dataset, which is a 2D array of Entries. Now we can import data into each Entry. You can see your array of entries by going to tab #2. Each Entry is displayed as a box. Click the boxes to select particular Entries you would like to import data into (e.g., all of them or just particular row, column, or individual Entry). You can also use the "Quick Selector" on the left side to select locations in the Dataset array.
In this Demo, we use Array Width 1 and Array Height 1 which means I only one entry