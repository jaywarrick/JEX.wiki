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