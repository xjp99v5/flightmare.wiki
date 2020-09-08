# At the beginning
Welcome to the flightmare development notes wiki!
This repository is forked from _https://github.com/uzh-rpg/flightmare.git_ and implemented in a newer platform. It is a test and also a second developing. I will keep notes in this project to give some feedbacks.

# Notes
## About the opencv4
If you encountered **/opencv2/opencv2/..., no such a directory or file**, you should add **_include_directories(${OpenCV_INCLUDE_DIRS})_** after **_find_package(OpenCV REQUIRED)_** in **_/flightmare/flightlib/CmakeLists_**.

## About the connection to Unity
fixed in original master.

## About the merge of the fork repository and the original master
1. git remote add upstream <original repo url>
2. git pull upstream master
3. git push origin
***

## About failing to start the gazebo
There are two problems when start the gazebo. 
1. _Error in REST request for accessing api.ignition.org_ 
[Solution](https://answers.gazebosim.org//question/22263/error-in-rest-request-for-accessing-apiignitionorg/)
    * Upgrade to Gazebo >= 9.1.0, which has Fuel disabled by default.
    * Update the server in ~/.ignition/fuel/config.yamlfrom https://api.ignitionfuel.org to https://api.ignitionrobotics.org.

2. _VMware: vmw_ioctl_command error Invalid argument._
[Solution](https://answers.gazebosim.org//question/13214/virtual-machine-not-launching-gazebo/)
    * unchecking "Accelerate 3D Graphics" option in the virtual machine settings.
    * increasing the amount of graphics memory to 2GB


