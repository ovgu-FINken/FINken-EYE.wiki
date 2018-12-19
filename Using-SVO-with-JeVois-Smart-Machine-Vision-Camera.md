![](http://jevois.org/assets/images/profile.png)
## Introduction and Requirements
This guide has been written with the JeVois A33 Camera model in mind. This particular device utilizes a Armhf based Cortex A7 processor, USB/Serial ports and a video camera, making it quite suitable for robot projects like the FINken-III.

The camera also offers its very own customized Linux distribution available [here](http://jevois.org/data/jevois-image-latest-8G.zip) which will be the one used for this integration process.

[...]

## Current To-Do:
* Test building ROS from source on Debian Stretch
* Fix multiple Ubuntu armhf virtualization issues
## Building the SVO Library
### Building natively on QEMU emulated ARM hardware
Current issues:
* initrd.img missing after Ubuntu 18.XX installation
* Unknown kernel panic for Ubuntu 16.04 install medium
* network adapter bridge wont work in Ubuntu 17.04 installation
#### Step 0: Setting up QEMU for ARM
One of the following packages needs to be installed in order to use the QEMU virtualization environment:
* qemu
* qemu-kvm
* libguestfs (optional although very helpful)


Creating the disk image   
`qemu-img create hda.img 20G`

Download the necessary Debian installation files:   
`wget http://ports.ubuntu.com/ubuntu-ports/dists/bionic-updates/main/installer-armhf/current/images/generic-lpae/netboot/vmlinuz`   
`wget http://ports.ubuntu.com/ubuntu-ports/dists/bionic-updates/main/installer-armhf/current/images/generic-lpae/netboot/initrd.gz`    

Start your new virtual system   
`qemu-system-arm -M virt -m 1024 \
  -kernel vmlinuz \
  -initrd initrd.gz \
  -drive if=none,file=hda.qcow2,format=qcow2,id=hd \
  -device virtio-blk-device,drive=hd \
  -netdev user,id=mynet \
  -device virtio-net-device,netdev=mynet \
  -nographic -no-reboot \`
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