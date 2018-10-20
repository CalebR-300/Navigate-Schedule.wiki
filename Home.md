# **Welcome to the Custom NPCs 'Navigate via Schedule' script wiki!**

## **What does it do?**
This script will make an NPC go from one place to another and stay there until their schedule tells them to move again. If the start and end destinations are longer than 20 blocks, you can assign navigation points to assist the NPC to travel long distances.
There is also a primitive animation assigning system, so you can vaguely make an NPC look like they are interacting with a block, or sitting on it, or whatever. This animation stuff is WIP, and NPC's don't even mount furniture yet (So they might sit 'on' a seat rather than 'in' it). This will be improved as I update the code.

## **How do I use it?**
Copy the script (_Navigate Schedule.txt_) to an NPC. You need to change the variable arrays to values that are useful to you; the spreadsheet provided will help (_NavTable Spreadsheet.xlsx_). Don't need change the code itself. It's all modular.
Good idea to make a copy of the spreadsheet per NPC you apply the script to (because each NPC will have a different schedule).

## **But what do the variables mean?**
**'schedule'** - The time (in ticks) that the NPC will start navigating to the next (timed) point. Specifying '-1' indicates that that a point is not time sensitive (it's a "nav-point"), just one used for navigating to the end point (next point with a specified time). (Remember there are 24,000 ticks in a MC day, tick 0 the first and 23,999 the last). A timed schedule point is the beginning of the current schedule, and also the end point of the previous timed point. So it's important your schedule goes in a loop.

**'toX/Y/Z'** - The X/Y/Z co-ords that you wish the NPC to navigate to. Don't make start and end points too far apart (more than 20 blocks).

**'rotate'** - Direction for NPC to face once at destination. (I may remove this for smarter interaction with furniture objects).

**'anim'** - The animation/pose for the NPC to use once at the destination. (This also will be replaced).

**'timeSync'** (code only) - If enabled, the code will automatically correct the NPC's schedule if the world time is changed (for whatever reason). Should be disabled (set to 'false'), if world time can't be changed via command.

**'SyncInterval'** (code only) - Determines how often the NPC checks for changes in world time. Default 400 (20 seconds). Only applies if timeSync is set to 'true'.

**'speed'** (code only) - Determines NPC's speed. Default 2. I assume this translates to 2 blocks a second.

**'diagnostics'** (code only) - If enabled, the NPC will speak as they navigate, giving you an idea what they are doing, and identify problems. Once you've determined the code works properly, set this to 'false'.

_This is not the final version of this code, I will be making improvements over time, and adding features. My ultimate goal is to make civilian NPC's more lively, perhaps even more Sim-like. This will likely necessitate the use of mods that add furniture. I will note what mods are required as I update._

