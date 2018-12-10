![](http://jevois.org/assets/images/profile.png)
## Introduction and Requirements
This guide has been written with the JeVois A33 Camera model in mind. This particular device utilizes a Armhf based Cortex A7 processor, USB/Serial ports and a video camera, making it quite suitable for robot projects like the FINken-III.

The camera also offers its very own customized Linux distribution available [here](http://jevois.org/data/jevois-image-latest-8G.zip) which will be the one used for this integration process.

[...]

## Building the SVO Library
### Building natively on QEMU emulated ARM hardware
Current issues:
* Not yet tested
#### Step 1: Setting up ROS for armhf
At the time writing our only option that won't require building ROS from source is using Ubuntu Bionic as host system.    
Please follow the [installation instructions](https://wiki.ros.org/melodic/Installation/Ubuntu) featured on the ROS wiki.

#### Step 2: Building the required libraries
Instructions found in [Building SVO with ROS on ODROID C0](https://github.com/ovgu-FINken/FINken-EYE/wiki/Building-SVO-with-ROS-on-ODROID-C0).

#### Step 3:

### Using Cross-Compilation for the Build process
Current issues:
* SVO won't build properly in catkin workspace (probably due to ROS not being built for ARM)
* Sophos library linking issues when building with CMake only (Possible solution: needs to be in different folder)


The following steps are largely based on the build instructions for [Building SVO with ROS on ODROID C0](https://github.com/ovgu-FINken/FINken-EYE/wiki/Building-SVO-with-ROS-on-ODROID-C0) with the difference of using armhf as the desired target architecture.

In order to set the correct flags in the CMake files for ARM processors (e.g., NEON flags), we introduced an environment variable that must be set.   
Type export ARM_ARCHITECTURE=True in your console before compilation or save it permanently in your .bashrc file

#### Step 1: