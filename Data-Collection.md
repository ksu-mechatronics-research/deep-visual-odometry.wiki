To collect your own data, you need to set up the necessary visual pipeline. This involves getting the camera intrinsic calibration matrix and correcting the image. Then you need to label the data using a traditional visual odometry method. We will use [orb-slam2](https://github.com/raulmur/ORB_SLAM2) or [rqt_svo](https://github.com/uzh-rpg/rpg_svo)
### Setting up a raspberry pi for collection:
https://gist.github.com/nickoala/8d7e0bc24be3cec459e63bc1eb8cc858

### Getting Calibration Data:
Follow the tutorial at:

http://wiki.ros.org/camera_calibration