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
***

3. git push origin

