This portion of the Wiki will focus on decompiling Stacklands.

# Step 1: Download [JetBrains dotPeek](https://www.jetbrains.com/decompiler/).

To make sure you're installing _only_ dotPeek, scroll down in the installer until you see `dotPeek (version)` and make sure the `Install` option is the only one selected.

![image](https://user-images.githubusercontent.com/102437721/174075377-d5a60a2d-844b-4bfc-816f-dee029c4a00e.png)

# Step 2: Decompiling the game
After successfully installing dotPeek, you can now proceed with decompiling Stacklands.

* In the top left, head to `File -> Open`
* Locate the directory where you have Stacklands installed
* Go to `Stacklands_Data/Managed`
* Find and open the file `GameScripts.dll`

**(NOTE: You can also open File Explorer to the side and drag and drop the .dll file within dotPeek.)**

To view the contents within `GameScripts.dll`, just click on the arrow next to it in the decompiler.
Most of the source code is located within `<Root Namespace>`.

![](https://cdn.discordapp.com/attachments/855186899048071178/986976748673572904/dotPeek64_DkyGhveNP5.gif)

# Step 3: Exporting Stacklands' source code

Right click on `GameScripts.dll` in dotPeek and click `Export to Project...`.

![image](https://user-images.githubusercontent.com/102437721/174081055-ea39ae13-f464-47a4-bfb7-99baf616ab13.png)

A new window will open, providing you with options to choose where to export the project.

![image](https://user-images.githubusercontent.com/102437721/174081099-1a35e1af-636c-4ba1-9bd8-7d73be4e421f.png)

# File guide
While most of the code you need for modding is in `GameScripts.dll`, some relevant code is stored in other files:

File | Content
--- | ---
`Assembly-CSharp.dll` | Code for the Sokpop intro
`GameScripts.dll` | Code of the actual game
`SokLoc.dll` | All localization related code