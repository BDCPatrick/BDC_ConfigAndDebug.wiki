Welcome to the BDC_ConfigAndDebug Documentation.<br><br>
# Installing the Plugin
## using C++
To install the Plugin, clone the [Repository](https://github.com/BDCPatrick/BDC_ConfigAndDebug) into your project's Plugins Folder.<br> Rightlick your Project's <code>*.uproject</code> File and select <code>Generate Visual Studio Project Files</code>, to let the Build Scripts gather all Data.<br>Open the Solution file (<code>*.sln</code>) and compile the project.<br>
The Plugin should be enabled by default and can be used.<br><br>
## no C++
Take the Plugin of your UE version from the [Releases Page](https://github.com/BDCPatrick/BDC_ConfigAndDebug/releases) and extract it to your Project's Plugins Folder, or download it from Fab.<br>
Open the project and open the Plugins Manager.<br>
Look for the <code>BDC Plugins</code> Section or search for "Config and Debug", to enable the Plugin.<br>
After enabling, restart the Editor to activate it.<br><br>
# The Functions and Tools
![OverviewImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebugOverview.png?raw=true)<br>
The Plugin offers functions to read and write the Project Settings, have a different Debug/Release Flow, and some tools for general purpose.<br>Following, I list all functions available.<br><br>
## Play-Mode Flow
![PlayModeImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_ModeFlow.png?raw=true)<br>
Beside the PLAY Button of the Editor, you can select in what PlaymMode you want to start the Game.<br>
According to that, the Plugin adds a Flowcontrol Function to either continue as Debug, or as Release play.<br>
While in the Editor, you can select the Play-Mode, the packaged build will **ALWAYS** use the Release path and ignore Debug.<br>
That way you can add Debugging stuff to your game, and leave it there, without the need to remove or cut on packaging.

## Project Settings
![projectImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Settings_Project.png?raw=true)<br>

## Window Settings
![WindowImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Settings_Window.png?raw=true)<br>

## Movie Settings
![MovieImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Settings_Movie.png?raw=true)<br>

## Monitor Utility
![MonitorImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Monitor.png?raw=true)<br>

## Array Utility
![ArrayImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Array.png?raw=true)<br>
