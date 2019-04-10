# Part I: Component fabrication
In this section, we will discuss the steps required to 
## Sub-Part 1: Material
To craft the parts to assemble the robot bartender, you will need the following:

* **Access** to a laser cutting machine
* **Access** to a 3D printer and an appropriate filament like PLA or ABS (about 000g will be needed for this project)
* **2x** 16" x 24" x 1/4" ABS sheets (alternatively, you can use acrylic/plexiglass, which is better, but expensive)

For the ABS sheets, you may use any color and any texture. In this guide, we will use black textured ABS. If you struggle to find 16" x 24" sheets, you can always use a bigger one that fit on your laser cutting machine. If you decide to use smaller sheets, you will need to manually add all the laser cut parts to new drawings to accomodate their size.

## Sub-Part 2: Printing
In the project repository, grab the following files located at BARUS\CAD\Blueprints\3D Print:
* Coupleur 1
* Coupleur 2
* Support moteur 1
* Support moteur 2
* Pinces

We suggest you set the filling for the coupling parts to 100% as those pieces are small and won't resist a great load if the infill is too low. That's it!
 
## Sub-Part 3: Cutting
In the project repository, grab the following files located at BARUS\CAD\Blueprints\Laser cut:

* BARUS Sheet1.svg
* BARUS Sheet2.svg

All the laser cut parts used to build the robot fit in 2x 16" x 24" ABS sheets (the second one is half full). Put the .svg files on a USB key and ajust the laser cutting machine parameters before starting the process. We suggest that you start by the second sheet, because it takes less time to cut compared to sheet #1 and you will be able to see if your settings are correctly adjusted. Be sure to double chef is the plastic sheet is correctly placed on the machine bed (must be in the top corner) as there will not be much space left on the outer sides of the sheet. For some of our pieces, the laser did not get trough the 1/4" thickness, so we also suggest to set the laser power accordingly or to set the number of times the laser get over the same area to 2. For the .DXF to .SVG conversion, we used [Inkscape](https://inkscape.org/), a free software used widely for vectorial drawings.

# Part II: Component assembly
You should open BARUS.SLDASM to visualise the final assembly while building the robot.
## Sub-Part 1: Axis 1 - Robot base
### Step 1: Glue 2x hex inside supports per hex side walls and repeat for each 6 hex side walls
![](https://i.imgur.com/VIjEEI7.png)
### Step 2: Glue all 6 sub-assemblies on the base plate

### Step 3: Screw one large bearing to the inner side of each hex assemblies

### Step 4: Glue 4 round plastic puck together. Repeat 4 times, then glue a 4 puck stack to each corners underneath the robot base

### Step 5: Screw one bearing hub to the center of the base

### Step 6: Screw a screw set hub to the small base gear

### Step 7: Screw the coupling to the motor plate, then screw the gear assembly on the coupling. Let loose to adjust later.
### Step 8: Screw the motor to the motor support (holes on the long side), and then screw the support on the base.

### Step 9 (optionnal): Drill holes and install the Open-CR board under the base.

First, we planned to set the micro-controller on the side, but if you want you could drill holes under the robot and install the Open CR under the base.

## Sub-Part 2: Axis 2 - Vertical arm
### Step 10:
 
### Step 10:

### Step 10:
### Step 10:
### Step 10:
## Sub-Part 3: Axis 3 - 4 bar mecanism and gripper

## Sub-Part 4: Motors and electronics
