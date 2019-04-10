##  1. Install the Open CR board on the Arduino IDE
A great tutorial already exists to do this step. Just follow the instructions in the section 4.3 of the following link:
http://emanual.robotis.com/docs/en/parts/controller/opencr10/ .

## 2. Get all the packages needed to run the Python code
You might need to download 2 packages to be able to run the Python code: **wxPython** (needed for the interface) and **pySerial** (useful for the communication with the Open CR). 

There are multiple ways to get these packages, however we recommend to download them with the help of _pip_. If you have Python 3.4 or 2.7.9, it already comes with it, otherwise you can follow this link: https://pip.pypa.io/en/stable/installing/#do-i-need-to-install-pip .

## 3. Clone this GitHub to get all the files
The title says it all ;)

## 4. Download the Open CR in the robot
* First, you'll need to plug the Open CR to the wall and to your computer. 
* Next, open the Open CR's code: _BARUS -> BARUS_CODE -> BARUS_OPENCR_CODE -> BARUS_OPENCR_CODE.ino_
* Finally, build it and download everything in the Open CR. The motors might move!

## 5. Launch the interface
With your Python IDE, run the interface: _BARUS -> BARUS_CODE -> BARUS_COMPUTER_CODE -> Barus_Interface_ULTIMATE.py_

**Note: The interface will not run if the Open CR is not connected to the computer.**

## 6. Enjoy your drinks!
Move the robot and create new recipes! **Have fun and remember: don't drink and drive!**

## Also...
_This tutorial was written without assuming that everyone had the same setup. Originally, the Python code was written with PyCharm under Windows 10. If you have any problems, feel free to leave an issue so that everyone can learn._