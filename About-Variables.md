# Essential Variables
**These variables must have a value, otherwise code won't work properly!**
### Schedule
The departure time at this point, specified in ticks (24000 ticks in a day, 0 = 6:00). The NPC will wait at this point until the time is met, then they will move on to the next point.
You can also assign schedule as -1. This will prevent the NPC from waiting at this point and move to the next on arrival. _Note that doing so will make NPC ignore other variable changes, unless there is a delay assigned._
### ToX/Y/Z
The location that the NPC should be at that point. X, Y and Z co-ords respectively.
# Optional Variables
**Assign as 0 if you don't need them, but don't leave blank. These extend the functionality of the code.**
### Rotate
The direction the NPC should face on arrival of point. **West = 90, North = 180, East = 270, South = 360.**
### Animation
The animation the NPC will play on arrival of point. **0 = normal, 1 = sit, 2 = sleep, 3 = hug/zombie pose, 4 = sneak, 5 = dance, 6 = aim bow, 7= prone/crawl, 8 = point (right), 9 = look down, 10 = wave, 11 = bow, 12 = shake head, 13 = nod.**
### Delay
The time in ticks that the NPC will wait at a point. Useful for quick stops that aren't time sensitive. **E.g. 20 ticks = 1 second delay.** _Will only be applied if schedule = -1._
### Move Arms
The NPC will move their arms upon arrival of point. **0 = N/A, 1 = right every interval, 2 = left every interval, 3 = alternate hands, 4 = right random, 5 = left random, 6 = either hand random** _Default interval is 40 ticks or 2 seconds_
### Item Left/Right
The item the NPC will hold in their left/right hand/s upon arrival of point. They will continue to carry the item until the next point with a specified schedule time or delay. Assigning 0 will remove the item.
Very specific format: **["item",damage]** I.e ["minecraft:dye",3] _cocoa beans/brown dye_
### Helmet/Shirt/Pants/Boots
Assigns a clothing item once at arrival of point. Will continue wearing it until next point will a specified schedule time or delay. Assigning 0 will remove the item.
Very specific format: **["item",damage]** I.e ["minecraft:leather_helmet",0] _intact helmet_
### Skin
Assigns the NPC's skin upon arrival of point. Will remain the same until next point with specified schedule time or delay. Assigning 0 will use whatever skin the NPC already has. _The skin must be in the custom NPC's skins folder!_
Very specific format: **"subfolder/texture"** I.e "humanmale/camosteve" _military steve skin_
# Other Variables
**These are not in the spreadsheet, but in the script.**
### OpenHours
Assigns the opening and closing time for trader NPCs. Measured in ticks (24000 ticks in a day, 0 = 6:00). First value is opening, second is closing.
### SyncInterval
How often the NPC will check for anomalies and make corrections to their schedule. Primarily the /time set command. Usually don't need to change this.
### Speed
How fast the NPC travels per tick (blocks per tick) whilst navigating.
### Diagnostics
When set to true, the NPC will provide information about what they are doing as they are navigating. Set this to false once the schedule is working correctly.
### TypoChecker
When set to true, NPC will check all item and armour variables for typos on NPC initialization. They will say 'all clear' if there are no errors. If they don't, there is a typo. _Doesn't check skins for typos!_ Set to false once the schedule is working correctly.
### SwingInterval
This is how often an NPC will swing their arm when assigned to do so. Lower numbers will swing faster, higher slower. Don't set lower than 20, unless you like lag.
# Future Plans
In future versions, I aim to merge the schedule and delay variables (schedule positive, delay negative). The toX, toY, and toZ variables will be merged into nested arrays (toXYZ [x,y,z]). Also considering the option for alternate routes, but not 100% sure how to implement yet. I will also modify the code so that animation/item/armour data can be assigned at navigational points.