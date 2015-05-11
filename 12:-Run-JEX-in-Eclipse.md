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

### If you wish to develop a *JEX Function only*, we have a template project that you can use.

3. Go to [https://github.com/jaywarrick/JEX-CTCPlugins](https://github.com/jaywarrick/JEX-CTCPlugins) and click the "Download ZIP" to download a copy of the source-code files stored on github. Likewise, forking the repository is a great way to do things if you are familiar with GitHub.

5. Import this downloaded source-code following the instructions from "Using Eclipse to run or edit/develop the JEX and JEX functions..."

1. Within Eclipse, go to Run > Run Configurations > the "(x)=Arguments" tab of the run configuration you have already created. In the "Program Arguments" text area, type "-fromJar" (without the quotes, case-sensitive). This signals to JEX that it is being run from the JEX jar that is imported via maven dependencies to properly load plugins.

1. Delete/Copy/Edit any of the template JEX Plugins that exist in the project for your purposes. Your plugins should show up in the list of JEX function shown on right-hand side of the "Process" tab (tab \#5).
