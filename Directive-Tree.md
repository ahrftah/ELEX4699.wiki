# Description
The automatic mode works by determining a directive ("state") to carry out. This breaks the automatic function into smaller functions which are easily testable and can be paired together.
Sub-directives are directives which are children of the directives above them- for example, if the current directive is to drive to the box pickup, the subdirective might be 'travel' or 'rotate'.

# Directives
At any point, the 'exit' and 'mode' commands can be sent by the client to exit the program and change the mode, respectively.
## idle
The forklift waits for the 'start' command from the user client. Once the 'start' command is received, it changes to the 'start' directive.
## start
The forklift starts up. 
It **pathfinds** a route from its current location to the box pickup location.
Using the path, it then **travel**s along straight lines and **rotate**s at pivot points to the desired location(s).
Once within a threshold distance of the desired location, it switches to **pickup**.
## pickup
The forklift **rotate**s until it is facing the wall. If no box is within its calibrated pickup distance, it determines how far it needs to move horizontally until it is in line. It moves until it reaches the wall, at which point

# Subdirectives
## travel
The travel subdirective takes a target location and drives

## rotate
The rotate subdirective turns the forklift until it is facing the desired direction.

## fork_up
The fork_up subdirective triggers the servo to lift the fork up.

## fork_down
The fork_down subdirective triggers the servo to set the fork down. This is used to

## pathfind
The pathfind subdirective takes in the forklift's current location on the warehouse floor and determines the shortest path to the target location.