### Cloning/Downloading the JEX git repository
The official site for bug tracking and the code repository is at
[https://github.com/jaywarrick/JEX](https://github.com/jaywarrick/JEX)

The project is structured as a Maven project which is automatically recognized by multiple java IDE's including Eclipse (at least starting with the "Kepler" version). To import the project into eclipse simply...

1. Clone/Download the git repository to your computer (see below for possible ways to do so).

2. Within Eclipse, choose File > Import... > Maven > Existing Maven Project, and follow the resulting dialog.
Select the JEX/pom.xml (notice all caps) and the pom.xml files under this pom (jex/pom.xml, core/pom.xml, and broken/pom.xml).

3. Create a "Run Configuration"

     * Select Run > Run Configurations...

     * Set the project to the project you just created that relates to the JEX/pom.xml

     * Set the "Main Class" to jex.Main (this class essentially runs the main class within the core/pom.xml related project containing most of the classes of JEX).

     * Under the "Arguments" tab of this same dialog window, add (without the surrounding quotes) "-Xmx1024m" to the "VM arguments:" text box to allow JEX to use up to 1024 MB of memory. Change accordingly as desired or needed for your application.

     * Choose to run the configuration to run JEX.

## If you wish to develop a *JEX Function only*, we have a template project that you can use.

3. Go to [https://github.com/jaywarrick/JEX-CTCPlugins](https://github.com/jaywarrick/JEX-CTCPlugins) and click the "Download ZIP" to download a copy of the source-code files stored on github. Likewise, forking the repository is a great way to do things if you are familiar with GitHub.

5. Import this downloaded source-code following the instructions from "Using Eclipse to run or edit/develop the JEX and JEX functions..."

1. Within Eclipse, go to Run > Run Configurations > the "(x)=Arguments" tab of the run configuration you have already created. In the "Program Arguments" text area, type "-fromJar" (without the quotes, case-sensitive). This signals to JEX that it is being run from the JEX jar that is imported via maven dependencies to properly load plugins.

1. Delete/Copy/Edit any of the template JEX Plugins that exist in the project for your purposes. Your plugins should show up in the list of JEX function shown on right-hand side of the "Process" tab (tab \#5).

### How to create a JEX Function

See [AdjustImage.java](https://github.com/jaywarrick/JEX/blob/master/core/src/main/java/function/plugin/plugins/imageProcessing/AdjustImage.java) for a current template on how to write a JEX funciton. In general, we use annotation processing to mark these classes as JEX functions or, more precisely, as classes that implement the JEXPlugin interface. Annotations are anything with the "@" symbol preceding them. The four types of annotations we use are @Plugin, @InputMarker, @ParameterMarker, @OutputMarker. @Plugin provides information about the function's name, description, and the toolbox is should be placed in. @InputMarker's and @OutputMarkers define the default names and types of database object that are used as inputs and outputs to the function. @ParameterMarker's defines the name, description, order in the user interface, and type of "widget" that should be used to allow the user to enter a value for the parameter. The type of the parameter (i.e., a String, Boolean, or Number) is defined by the type of variable (e.g., "String pathToFile;")that is listed in the line directly below the annotation. This way of doing things provides a very explicit, compact, and simple way to define function inputs, outputs, and parameters and enables automatic generation of user interfaces for each function. Search other functions in folders adjacent to the AdjustImage.java file for examples on different widgets that are available. Bascially, there are single-line text boxes, dropdowns, check boxes, file-choosers, and multi-line text boxes/editors intended for entering scripting commands to pass to functions (e.g., for functions that leverage R or Octave).

Typically to develop such functions, it is easiest to just clone the repository and run JEX from source-code using a java IDE such as eclipse. We would suggest creating a folder adjacent to the folder used for the AdjustImage.java function or to add to one of the existing adjacent folders.

### Contributing to JEX itself

If are an experienced programmer that would like to be part of the team that develops JEX in a more direct manner, please contact us by creating an "issue" and we'll see if we can't set you up as a "developer" on this repository so you can sync changes directly to the source-code.

Otherwise, you can "mess around" all you like by forking the repository as described below.

1. Go to [www.github.com](http://www.github.com) and create a username and password.

2. From the github website, download and install the GitHub.app (available for all major platforms)

3. Go to [http://github.com/jaywarrick/JEX](http://github.com/jaywarrick/JEX) and click the "Fork" button to create a copy of the source-code files stored on github as part of your new account and completely editable by yourself without impact on the original code at [http://github.com/jaywarrick/JEX](http://github.com/jaywarrick/JEX). You should now have been redirected to your new forked repository (i.e., a website with the an address similar to [http://github.com/JEX](http://github.com/JEX)).

4. Now click the "Clone in Desktop" button to save your forked repository to your computer via the GitHub.app you installed.

5. Import this downloaded source-code following the instructions from "Using Eclipse to run or edit/develop the JEX and JEX functions..."

After making a saving edits to your forked version of the JEX repository (see "Cloning the JEX git repository" "Option B") you can use the GitHub.app to "sync" your changes with the version of your source-code stored on GitHub. If you have made changes that you would like incorporated into the original JEX respository you can create and submit a pull request. This sends a message to us with your code changes in a way that your changes can be easily integrated into JEX. This way you don't have to worry about "messing up" any code.

To keep your forked repository up-to-date with changes to the original JEX, termed the "upstream" repository, you need to use the command line git tools. See [here](https://help.github.com/articles/syncing-a-fork/) for updating your fork.

