

# Commands


## display

Display the latest scan information

Usage
`display [-lg]`

### Options

#### -l (list)

Outputs the latest scan data as a list of detected objects

#### -g (grid)

Outputs the latest scan data as a set of three grids, with the ship in the middle, for example

WiP (x3)
```
..12345678901234567.
.###################
1#.................#
2#.................#
3#.................#
4#.................#
5#...A.............#
6#.................#
7#.................#
8#.................#
9#........^........#
0#.................#
1#.................#
2#.................#
3#.................#
4#.................#
5#.........b.......#
6#.................#
7#.................#
.###################
```
### Output

Displays the last scan data


## match

Directs the ship's computer to try to match the relative velocity of another object

Usage
`match [targetID]`

With no target ID, displays the current status of the match.

Any setting to thrust will disable match.

## orient

Change the desired orientation of the ship. For now, instantaneous

Usage
`orient <x,y,z>[,u]`

Sets the desired orientation to x,y,z and optionally up, relative to current orientation. May be limited to degrees per second, or something, I don't know.

## scan

Perform a sensor scan

Usage 
`scan [-p power] [-o object] [-a array]`

### Options

#### -p power

Specify the power to scan with. If omitted, max power is used

#### -o object

Specify which object to scan. Automatically narrows the scan to obtain maximum information from the object. If omitted, preforms a general scan

#### -a array

Specify which scanning array to use. If omitted use default/use last?

### Output

If scan has been successfully initiated or not. Results will be returned as they are received if monitor scan results is on


## thrust

Usage

`thrust [X,Y,Z] [value]`

Sets thrust to the specified amount in the X,Y,Z direction. If X,Y,Z not specified, thrust will be applied in the *forward* direction (that is, [1,0,0]). The ship may not allow thrusting in direction other than forward

The vector supplied will be scaled by `value`

No parameters will return current thrust vector

### Output

If command was successful, and resulting thrust vector
