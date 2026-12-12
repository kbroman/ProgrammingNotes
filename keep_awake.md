preventing computer from sleeping

...use a tool that simulates user actions with the mouse or keyboard

see https://cmetcalfe.ca/blog/prevent-auto-lock-by-simulating-activity.html
ydotool https://github.com/ReimuNotMoe/ydotool
move mouse 1 pixel and then back every minute

need to run 
ydotoold &

ydotool mousemove -x 1 -y 1
ydotool mousemove -x -1 -y -1

... created a bash script keep_awake

#!/bin/sh

ydotoold &

while true; do
    ydotool mousemove -x 1 -y 0
    ydotool mousemove -x -1 -y 0
    sleep 60
done

