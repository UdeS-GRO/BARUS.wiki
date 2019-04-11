# Part I: Component fabrication
## Sub-Part 1: Material
To craft the parts to assemble the robot bartender, you will need the following:

* **Access** to a laser cutting machine
* **Access** to a 3D printer and an appropriate filament like PLA or ABS (about 80g will be needed for this project)
* **2x** 16" x 24" x 1/4" ABS sheets (alternatively, you can use acrylic/plexiglass, which is better, but expensive)

For the ABS sheets, you may use any color and any texture. In this guide, we will use black textured ABS. If you struggle to find 16" x 24" sheets, you can always use a bigger one that fits on your laser cutting machine. If you decide to use smaller sheets, you will need to manually add all the laser cut parts to new drawings to accomodate their size.

## Sub-Part 2: Printing
In the project repository, grab the following files located at BARUS\CAD\Blueprints\3D Print and slice them:
* Base_Gear Coupling.STL
* Base_Gear Coupling.STL or Arm1_Gear Coupling.STL (see step 18)
* Base - Motor support.STL
* Support_moteur_vertical.STL
* Gripper_L_FINAL_STL.STL
* Gripper_R_FINAL_STL.STL

We suggest setting the filling for the coupling parts to 100% as those pieces are small and won't resist a great load if the infill is too low. That's it!
 
## Sub-Part 3: Cutting
In the project repository, grab the following files located at BARUS\CAD\Blueprints\Laser cut:

* BARUS Sheet1.svg
* BARUS Sheet2.svg

All the laser cut parts used to build the robot fit in two 16" x 24" ABS sheets (the second one is half full). Put the .svg files on a USB key and adjust the laser cutting machine parameters before starting the process. We suggest that you start by the second sheet, because it takes less time to cut compared to sheet #1 and you will be able to see if your settings are correct. Be sure to double check if the plastic sheet is correctly placed on the machine bed (must be in the top left corner) as there will not be much space left on the outer sides of the sheet. For some of our pieces, the laser did not get trough the 1/4" thickness, so we also suggest setting the laser power accordingly or to set the number of times the laser passes over the same area to 2. For the .DXF to .SVG conversion, we used [Inkscape](https://inkscape.org/), a free software used widely for vectorial drawings.

# Part II: Component assembly
You should open BARUS.SLDASM to visualize the final assembly while building the robot. The glue mentioned in this assembly is ABS cement. You are free to use any other glue, but ABS cement works best. The usual color for this cement is yellow and you will find it in any hardware store that sells piping products.

## Sub-Part 1: Axis 1 - Robot base
### Step 1: Glue 2x hex inside supports per hex side walls and repeat for each 6 hex side walls.
![](https://i.imgur.com/VIjEEI7.png)

### Step 2: Glue all 6 sub-assemblies on the base plate.
![](https://i.imgur.com/Vw2N5LH.png)

### Step 3: Screw one large bearing to the inner side of each hex assemblies.
![](https://i.imgur.com/KFBPIYV.png)

### Step 4: Glue 4 round plastic pucks together. Repeat 4 times, then glue a 4 puck stack under each corners of the robot base.
![](https://i.imgur.com/2ThNLif.png)

### Step 5: Screw one bearing hub to the center of the base.
![](https://i.imgur.com/wBZItcu.png)

### Step 6: Screw a set screw hub to the small base gear.
![](https://i.imgur.com/bleSjCu.png)

### Step 7: Screw the coupling to the motor plate, then screw the gear assembly on the coupling.
![](https://i.imgur.com/TGgLajC.png)

### Step 8: Screw the **XL-430** motor to the motor support (holes on the long side), and then screw the support on the base. Leave loose to adjust later.
![](https://i.imgur.com/9RQuwik.png)

### Step 9 (optionnal): Drill holes and install the Open-CR board under the base.
![](https://i.imgur.com/wCXwgG7.jpg)

At first, we had planned to set the micro-controller on the side, but, if you want, you could drill holes under the robot and install the Open CR under the base as there is just enough space for it.

## Sub-Part 2: Axis 2 - Vertical arm

### Step 10: Glue the two flanges with the web.
![](https://i.imgur.com/KMnTFk9.png)

Make sure to apply glue on all the surfaces that are in contact with each other.
 
### Step 11: Glue the two shaft supports on the flanges.
![](https://i.imgur.com/rQSyV0W.png)

### Step 12: Glue the assembly on the large base gear.
![](https://i.imgur.com/5a8dHxP.png)

### Step 13: Screw a set screw hub under the large gear and run a 4" shaft through it. Secure the shaft using the screw on the set screw hub.
![](https://i.imgur.com/hZFMEKe.png)

### Step 14: Attach the two shaft plates on the web to secure the shaft even more and to conceal it.
![](https://i.imgur.com/KeHUGzO.png)

### Step 15: Insert the shaft in the bearing hub at the center of the robot base.
![](https://i.imgur.com/u9QKErz.png)

The gear should roll smoothly on the 6 large bearings screwed in the hex sides.

### Step 16: Adjust the base motor support to have a good connection between the two base gears.
![](https://i.imgur.com/HSKOMJF.png)

The teeth should be not too far, but not too close either. Test the movement transmission before securing the motor support.

### Step 17: Screw the **XM-430** to the other motor support (holes on the short side) and loosely screw the motor support on the web.
![](https://i.imgur.com/geXAyXt.png)

### Step 18: Repeat step 6 and 7 for the smallest gear.
![](https://i.imgur.com/vHrL4Ze.png)

Optionnaly, we developped a stronger coupling that you can use to replace the standard one. It requires an extra set screw hub and a 2" shaft. Here is a picture of it installed. 
![](https://i.imgur.com/h2eWzCP.jpg)

## Sub-Part 3: Axis 3 - Four bar mechanism and gripper.

### Step 19: Screw a set screw hub on the large arm gear and on two of the four long bars.
![](https://i.imgur.com/6eO76ZQ.png)

### Step 20: Install 4 bearings; one in each shaft holes on the shaft support parts.
![](https://i.imgur.com/NZcHKEC.png)

### Step 21: Slide a 6" shaft in the two shaft holes.
![](https://i.imgur.com/Y8btNFc.png)

### Step 22: For the lower shaft, slide 6 shaft spacers and one bar with the set screw hub facing outward on each side. Secure the hubs. Then, for the upper shaft, slide 2 shaft spacers, 1 bearing, one bar without a set screw hub, another bearing, a shaft spacer and, finally, a shaft collar.
![](https://i.imgur.com/YfJCaEM.jpg)

If you followed the instructions correctly, it should look like the photo above. Secure the collars and the set screw hub before moving to the next step. It is normal if the upper bars goes left and right on the bearing a little. 

### Step 23: Slide the large arm gear on the shaft above the XM-430 motor. Adjust the gears by sliding the motor support to get the gear teeth right. Secure the set screw hub on the large arm gear and the small arm gear .
![](https://i.imgur.com/rTq2lhR.png)

### Step 24: Glue the gripper plate to the two small gripper bars.
![](https://i.imgur.com/O0VW2fA.png)

### Step 25: Screw the gripper aluminium bracket to the gripper plate
![]()

### Step 26:
![](https://i.imgur.com/xhhvB28.jpg)

### Step 27:
![]()

### Step 28:
![]()

### Step 29:
![]()