halfCircleROI:  
function
  
Description:
  Given a bit of information about the camera and image parameters, and a perticular direction of interest, this function will create a mask covering the area of the image plus or minus 90 degrees, so that only half the image has any operations performed to it. It is an attempt to reduce runtime cost.
***
Principle of Operation:
  CV2's ellipse allows for a semicircle to be drawn, so this converts certain info into the inputs for that.
***
Inputs:
  [IMAGE](https://github.com/cbrahana/FRC-Localizer-Systems/wiki/IMAGE): pixel radius of lens image, total image size, centerpoint of image
  direction: The angle that odometry thinks the POI makes _relative to the robot_. 
Outputs: 
  img: an unapplied mask
  