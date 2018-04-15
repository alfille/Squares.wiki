squares.py is a python program

Assuming you have python (especially python version 3+) installed you can type at the command prompt:

> python3 squares.py

This solves the default 13x13 square packing.
But perhaps you want something different, then you need to add command line options.

For a list, use "-h"

> python3 squares.py -h
usage: squares.py [-h] [-m [MAXIMUM]] [-s] [-3] [-q] [N] [M] [O]

> Fit Squares in large Square (rectangle) -- find fewest needed. 2018 by Paul H
> Alfille

> positional arguments:

>   N                     Width of large box (default 13)

>   M                     Height of large box (default Square)

>   O                     Depth of large box (default Cube)


> optional arguments:

>   -h, --help            show this help message and exit

>   -m [MAXIMUM], --maximum [MAXIMUM]

>                         Maximum size of tiling square allowed

>   -s, --show            Show the solutions graphically

>   -3, --cube            3-D solution -- cubes

>   -q, --quiet           Suppress more and more displayed info (can be
>                         repeated)

