Following is a list of known issues - These issues are awaiting to be fixed. Should you have an issue whilst using Autosu!, check if it exists here before opening an issue.

**Perferct Circle Pathing Error**

When completing a perfect circle slider that has an angle of more than 180 degrees, the shorter path is taken (the other part of the circle).

**Beizer Curve Pathing Error**

There is an error when computing the path to take for beizer curves - sliders with smooth turns or extremely long sliders (See the one at the end of *Chandelier* by King (#751785) for an example).

**Mouse Snapping**

Snapping may occur when navigating to the head of some sliders. This is easily spotted using replay software like Circleguard.

This is caused by the mechanism that forces the cursor to its destination at judgement time regardless of whether the movement queue has been cleared. This ensures proper hitting of notes even when HNAV is faulty. An option will be added to disable this mechanism.

**HNAV Fault for Fast Beatmaps**

On some extremely fast beatmaps, or on Hardrock of fast beatmaps, autopilot may fail to keep up with the song. Behaviors include missing multiple notes, illumination of the `MNAV DESYNC` annunciator, illumination of the `HNAV FAULT` annunciator, and direct snapping of the cursor to targets.

Keep in mind that Autosu! does not read/write memory or do low level operation, and instead uses the most accurate timing method available to the Windows operating system (as of right now, each mouse movement takes at least 1 millisecond realtime). Such timing method may not be necessarily suffcient for these fast Beatmaps and error, perhaps, is inevitable.