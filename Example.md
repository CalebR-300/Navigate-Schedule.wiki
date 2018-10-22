# The Problem...
![The problem to solve...](https://images2.imgbox.com/b8/47/s3eTKiJs_o.jpg)
So, in this demonstration, we want our NPC to start at the chair, dance at the jukebox during the day, then once it's night, return to the chair to rest until morning (then repeat).

# The Solution!
![The solution in spreadsheet. Make sure to copy the output to the correct variables in the script.](https://images2.imgbox.com/3e/ba/YPnyi8CZ_o.jpg)

**Column B:** The NPC's start point is his chair, and at 6:00 (schedule tick 0) the NPC starts his route to the jukebox. _Remember that schedule represents departure time._ Because the NPC is assigned to sit on the chair (rather than be near it), this column also specifies the location of the chair (toX 11, toY 71, toZ 172), to rotate west (90, where the chair is facing) and to sit (anim 1).

**Column C:** Because the destination (jukebox) is too far to travel in one go (more than 20 blocks), we need a navigation point. To specify a navigation point, -1 is used in schedule. Once again, the location is set in toX/Y/Z. Rotation and animation are unimportant to navigation points*, so are both assigned to 0.

**Column D:** This is the jukebox, the end point of the previous navigation, and the start point of the NPC's next move. Because they will leave at night, schedule is 12000 (18:00). Location is the block adjacent to the jukebox (otherwise the NPC would stand on it). Rotation is south (360) to face the jukebox, and animation is dance (5).

**Column E:** Once again, to return to distance is too far to return in one step; use a navigational point! Once again, schedule is -1, specify the location of the point, and ignore rotation and animation (0)*.

**Column F:** Why isn't there another point? Because the navigational code works in a loop, the last point in the day will arrive at the first point in the day.

Keep in mind this is a very basic example, you can assign way more way more schedule points, and you can use multiple navigational points in a row to reach a destination.

_*Upcoming feature, not shown: I'm in the process of writing 'delays' into navigational points, which will cause the NPC to pause for the duration specified in the delay. The NPC will use the rotation and animation during the delay, meaning that in these cases, animation and rotation would be relevant._
