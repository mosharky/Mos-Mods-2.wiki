*This is the information hub for the realm server thing! Take a look at the sidebar for faster navigation.*

- The modpack, so far, has 260 mods. A good chunk of them are library or dependencies; they do nothing.
- 4gb of ram allocation is required

# Navigation
- [Guides](https://github.com/mosharky/realm-gaming/wiki#guides)
	- [Installing the modpack](https://github.com/mosharky/realm-gaming/wiki#installing-the-modpack)
	- [Allocating more ram](https://github.com/mosharky/realm-gaming/wiki#allocating-more-ram)
	- [Modifying the modpack](https://github.com/mosharky/realm-gaming/wiki#modifying-the-modpack)
	- [Updating the modpack](https://github.com/mosharky/realm-gaming/wiki#updating-the-modpack)
- [Additional Information](https://github.com/mosharky/realm-gaming/wiki#additional-information)
	- [Useful commands](https://github.com/mosharky/realm-gaming/wiki#useful-commands)


***
<b><h1 align="center">Guides</h1></b>

## Installing the modpack

1. Install the Standalone version of CurseForge from https://www.curseforge.com/download/app#download-options
2. Once installed, open CurseForge. You should see a menu to choose which game you'd like to modify. Click Minecraft.
3. In the next menu (My Modpacks), on the top right, click "Create Custom Profile" and press "import a previously created profile"

![](https://i.imgur.com/je11mGX.png)


4. Download the [latest modpack update](https://github.com/mosharky/realm-gaming/releases/latest) file and import it
5. You should now see a new instance, "Minecraft Realm Gaming". You can start playing from here! Just hover over the instance and hit "play".





## Modifying the modpack
If you want to modify the modpack at all, you can only add & remove "Client" and "Performance" mods if you'd like to play on the server.

Before you modify, you should:
1. Click on the "Minecraft Realm Gaming" instance
2. On the right right, there's a button with three dots. Click it and select "Profile options"
![](https://i.imgur.com/2kWIsLN.png)

3. Make sure the "Allow content management for this profile" checkbox is checked

### How to add a mod
1. Click on the "Minecraft Realm Gaming" instance (or right-click on the instance itself and "Add More Content")
2. Click on the puzzle piece icon on the right, "Add More Content"

### How to remove a mod
1. Click on the garbage icon to the right of each listed mod

### How to disable a mod
1. Click on the toggle bar thing to the very right of any mod. Grayed out = disabled


## Updating the modpack
If an update occurs, everyone will have to import the zip file again. This means that some client-side data won't transfer (minimap data, personal modifications to the modpack, settings, keybinds, etc)

In order to update, just repeat steps 3-5 of the [installation guide](https://github.com/mosharky/realm-gaming/wiki#installing-the-modpack), except with the [latest version](https://github.com/mosharky/realm-gaming/releases/latest) of the modpack.

For the next two things, you'll want to have the folders of both the old and new instance open by:
1. Going to the "My Modpacks" menu in CurseForge
2. Right-clicking on each instance and selecting "Open folder"

### Transferring map data
1. Copy-paste the `XaeroWaypoints` folder from the old instance to the new
2. Copy-paste `XaeroWorldMap` folder from the old instance to the new

### Transferring settings/keybinds
1. Copy-paste the `options.txt` file from the old instance to the new


## Transferring map data to a new IP
The server IP might change due to an oopsie or two, so here's how to migrate your map data to the new IP

1. Go to the "My Modpacks" menu in CurseForge
2. Right click on the modpack instance and select "Open folder"
3. Go to the "XaeroWaypoints" folder
4. Delete the `Multiplayer_[new ip here]` folder if you loaded into the game already
5. Rename the `Multiplayer_[old ip here]` to `Multiplayer_[new ip here]`
	- keep in mind that the ip shouldn't have the port (the colon and the numbers after it)
6. Repeat for the "XaeroWorldMap" folder


***

<b><h1 align="center">Performance</h1></b>

## Allocating more ram
The modpack needs just a bit more ram allocated than vanilla Minecraft.
1. On CurseForge, on the bottom left, click the cog-wheel icon "Settings"
2. Go to Game Specific settings with Minecraft
3. Scroll down to Java settings and allocate your desired memory with the slider
   - 4000MB of memory is required at a minimum
   - 4200MB is the maximum that can be allocated if you have 8GB of ram without crushing your computer
     - If your system runs on Windows 10 or lower, you might be able to allocate 5000MB
   - 6000-8500MB of memory is recommended if your system has more than 16gb of ram
     - Do not go higher than 8500MB. You'll lose performance.


## Optimizing memory usage
1. On CurseForge, on the bottom left, click the cog-wheel icon "Settings"
2. Go to Game Specific settings with Minecraft
3. Scroll down to "Additional Arguments" and paste:
```
-XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:+PerfDisableSharedMem -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

## Increasing FPS
Besides changing in-game settings, you could try to add some mods:
- [Methane](https://modrinth.com/mod/methane)


***


<b><h1 align="center">Additional Information</h1></b>
- If you want shaders, you'll have to install the [Oculus](https://www.curseforge.com/minecraft/mc-mods/oculus) mod. It could introduce a few visual bugs, even if you're not using shaders, so we opted to keep this mod out of the modpack and leave it as a choice for anyone to make
- You can check out every mod we've got when on the main menu with the "Mods" button
	- if you'd like to disable the sound physics mod, you can by navigating to it and configuring it 
- About that right-hand item display stuff:
	- You can toggle the display by pressing CTRL + O. Might be beneficial since the inventory menu might not perform to your liking because of the item display
	- Pressing "R"  on an item will show you how to obtain it (what recipes output that item)
	- Pressing "U" on an item will show you its uses (what recipes use that item)
- You can press 0 in your numpad to configure the widget at the top of your screen when you look at something
- There are multiple resource packs packaged with the modpack - I'd recommend enabling Fresh Animations!
- You can craft the Animal Dictionary to see where each newly added animal is found and what they do!


## Useful commands
*ignore the [ ] brackets*

### Misc commands:
- `/kickme` - Kicks yourself from the server
- `/trashcan` - Opens an inventory where items get deleted when placed in and closed
- `/hat` - Puts item currently in main hand in helmet slot making it your 'hat'
- `/nickname [newname]` - Changes nickname in chat

### Teleport commands:
- `/back` - Teleports to previous location
- `/spawn` - Teleports you to spawn
- `/rtp` - Teleports you to a random location 500-30,000 blocks from spawn

- `/home [name]` - Teleports to a home
- `/sethome [name]` - Sets home
- `/delhome [name]` - Deletes a home
- `/listhomes` - Lists all homes

- `/warp [name]` - Teleports to a warp
- `/setwarp [name] `- Sets warp (admins only)
- `/delwarp [name]` - Deletes a warp (admins only)
- `/listwarps` - Lists all warps

- `/tpa [player]` - Requests teleportation to player
- `/tpahere [player]` - Requests player to teleport to you
- `/tpaccept [id]` - Accepts request (will have a button for it on screen)
- `/tpadeny [id]` - Denies request (will have a button for it on screen)