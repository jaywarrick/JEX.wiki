### How to create a JEX Function

#### Summary

See [AdjustImage.java](https://github.com/jaywarrick/JEX/blob/master/core/src/main/java/function/plugin/plugins/imageProcessing/AdjustImage.java) for a current template on how to write a JEX funciton. In general, we use annotation processing to mark these classes as JEX functions or, more precisely, as classes that implement the JEXPlugin interface. Annotations are anything with the "@" symbol preceding them. The four types of annotations we use are @Plugin, @InputMarker, @ParameterMarker, @OutputMarker. @Plugin provides information about the function's name, description, and the toolbox is should be placed in. @InputMarker's and @OutputMarkers define the default names and types of database object that are used as inputs and outputs to the function. @ParameterMarker's defines the name, description, order in the user interface, and type of "widget" that should be used to allow the user to enter a value for the parameter. The type of the parameter (i.e., a String, Boolean, or Number) is defined by the type of variable (e.g., "String pathToFile;")that is listed in the line directly below the annotation. This way of doing things provides a very explicit, compact, and simple way to define function inputs, outputs, and parameters and enables automatic generation of user interfaces for each function. Search other functions in folders adjacent to the AdjustImage.java file for examples on different widgets that are available. Bascially, there are single-line text boxes, dropdowns, check boxes, file-choosers, and multi-line text boxes/editors intended for entering scripting commands to pass to functions (e.g., for functions that leverage R or Octave).

Typically to develop such functions, it is easiest to just clone the repository and run JEX from source-code using a java IDE such as eclipse. We would suggest creating a folder adjacent to the folder used for the AdjustImage.java function or to add to one of the existing adjacent folders. 

Packages and classes referred to in the template can be found at 

[https://github.com/jaywarrick/JEX]

[https://github.com/jaywarrick/JEX-CTCPlugins]

#### JEX Function coding standards/guidelines

The following is a template for coding a JEX Function.

Guidelines for structure/order of function code.

1.	Import necessary classes

2.	Use @Plugin annotation to describe the function

3.	Define an empty constructor (necessary for instantiating new instances for threading capabilities).

4.	Use @InputMarker annotations to mark JEXData variables as function inputs.

5.	Use @ParameterMarker annotations to mark primitive variables (i.e., String, double, integer, boolean etc…) as variables to be defined by the user in the user interface. Examples of different types of parameter “types” or widget interfaces are provided as examples in the “Template.java” file listed below.

6.	Use @OutputMarker annotations to mark JEXData variables as function outputs.

7.	Override “getMaxThreads()” method to return the maximum number of possible threads for this function. If using a static variable to share information between different instances of JEXFunctions, this should return 1 to avoid unintended function behavior.

8.	Define the “run” using the same signature for defining the actual operations to be performed on the inputs with the defined parameters for creating the defined outputs.

9.	If possible, within the “run” method include the example if statement to check if the user has canceled the function to be able to quit early before completion of calculations.

10.	If possible, within the “run” update the user interface as shown in the example to indicate the percent progress of the function.

11.	Set the JEXData output of the function using the classes in the Database.DataWriters package

12.	Place any additional methods needed to help simplify code in the “run” method near the end of the file.
