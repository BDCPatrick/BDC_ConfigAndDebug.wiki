Welcome to the BDC_ConfigAndDebug Documentation.<br>
![Thumbnail](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/BDC_Design_ConfigAndDebug_Thumb.png?raw=true)<br><br>
# Installing the Plugin
## using C++
To install the Plugin, clone the [Repository](https://github.com/BDCPatrick/BDC_ConfigAndDebug) into your project's Plugins Folder.<br> Rightlick your Project's <code>*.uproject</code> File and select <code>Generate Visual Studio Project Files</code>, to let the Build Scripts gather all Data.<br>Open the Solution file (<code>*.sln</code>) and compile the project.<br>
The Plugin should be enabled by default and can be used.<br><br>
## no C++
Take the Plugin of your UE version from the [Releases Page](https://github.com/BDCPatrick/BDC_ConfigAndDebug/releases) and extract it to your Project's Plugins Folder, or download it from Fab.<br>
Open the project and open the Plugins Manager.<br>
Look for the <code>BDC Plugins</code> Section or search for "Config and Debug", to enable the Plugin.<br>
After enabling, restart the Editor to activate it.<br><br>
## FAB
You can support my Work by buying the Plugin from Fab.com.<br>You then can download the Plugin through your Fab library.<br>The Library Version is the same as the latest of the [Releases Page](https://github.com/BDCPatrick/BDC_ConfigAndDebug/releases).<br><br>
# The Functions and Tools
![OverviewImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebugOverview.png?raw=true)<br>
The Plugin offers functions to read and write the Project Settings, have a different Debug/Release Flow, and some tools for general purpose.<br>Following, I list all functions available.<br><br>
## Play-Mode Flow
![PlayModeImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_ModeFlow.png?raw=true)<br>
Beside the PLAY Button of the Editor, you can select in what Play-Mode you want to start the Game.<br>You also can select a couple of GameplayTags here, to allow Filtered Nodes of the <code>GetCurrentPlaySetupFiltered</code> to run Debug only in specific cases.<br>
According to that, the Plugin adds a Flowcontrol Function to either continue as Debug, or as Release play.<br>
While in the Editor, you can select the Play-Mode, the packaged build will **ALWAYS** use the Release path and ignore Debug.<br>
That way you can add Debugging stuff to your game, and leave it there, without the need to remove or cut on packaging.<br><br>
• <code>GetCurrentPlaySetup</code> Fires "Release" when in Release Mode, and always in a packaged Game. "Debug" only fires in Editor Play and when Debug Mode is selected.<br>
• <code>GetCurrentPlaySetupFiltered</code> As the unfiltered Version. But "Debug" is only fired, if all tags of the Selection in the Node, are active in the Selection beside the PLAY Button.

## Project Settings
![projectImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Settings_Project.png?raw=true)<br>
The Project Settings Functions do allow you to read out the placed Strings and Options of the Project Section of the ProjectSettings, at runtime.<br>
Showing project title, version number or special texts from the Settings, those are the Nodes for this.<br>
The Plugin also offers "Set" function for each Setting, which are working in Editor only. The use case is f.e. Editor Utility Widgets.

## Window Settings
![WindowImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Settings_Window.png?raw=true)<br>
The Project Settings Functions do allow you to read out the set Options of the Window and Game Viewport Section of the ProjectSettings, at runtime.<br>
The Plugin also offers "Set" function for each Setting, which are working in Editor only. The use case is f.e. Editor Utility Widgets.

## Movie Settings
![MovieImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Settings_Movie.png?raw=true)<br>
The Project Settings Functions do allow you to read out the Options of the Movie and Media of the ProjectSettings, at runtime.<br>
Use case would be f.e. to show the player a "Skip" Icon, for when Videos are skippable.<br>
The Plugin also offers "Set" function for each Setting, which are working in Editor only. The use case is f.e. Editor Utility Widgets.

## Monitor Utility
![MonitorImage](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Monitor.png?raw=true)<br>
The Monitor utility allows to read and List Setting relevant Details of all installed Monitors of the Player's hardware, and also allows switching to specific Monitors at runtime.<br>

## Array Utility
### Index Dimension conversion
![ArrayImageConvertIndex](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_Array.png?raw=true)<br>
The Array utility is a work in progress Category and will be extended over time.<br>
Right now, it offers two Nodes to Convert a 1D-Index to a Multidimensional-Index, and back.<br>
### Sorting Systems
![ArrayImageSorting](https://github.com/BDCPatrick/BDC_ConfigAndDebug/blob/main/Resources/ConfigAndDebug_ArraySorting.png?raw=true)<br>
• String-, Text- and Name-Arrays can be sorted alphabetically, reversed alphabetically, and even both plus reversing each String, Text or Name as a whole(starting from the back of the Str/txt/Nam)<br>
• Int-, Int64- and Float-Arrays can be sorted in Order increment, decrement, or in lexicographical order.<br>
• Vector-, Vector2D-, IntPoint- and Margin-Arrays, can be ordered as Numbers, by their individual Fields.<br>
    - X, Y, Z<br>
    - X, Y<br>
    - Left, Top, Right, Bottom<br>
• Resolution Arrays of Format <code>1920x1080 wf</code>, no matter what resolution or modifier at the end, can also be sorted from highest to lowest, or reversed.