![](http://jevois.org/assets/images/profile.png)
## Introduction and Requirements
This guide has been written with the JeVois A33 Camera model in mind. This particular device utilizes a Armhf based Cortex A7 processor, USB/Serial ports and a video camera, making it quite suitable for robot projects like the FINken-III.

The camera also offers its very own customized Linux distribution available [here](http://jevois.org/data/jevois-image-latest-8G.zip) which will be the one used for this integration process.

[...]

## Current To-Do:
* Test building ROS from source on Debian Stretch
* Fix multiple Ubuntu armhf virtualization issues (aborted for now)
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
`qemu-img create -f qcow2 hda.qcow2 32G`

Download the necessary Debian installation files:   
`wget http://http.us.debian.org/debian/dists/stretch/main/installer-armhf/current/images/netboot/vmlinuz`   
`wget http://http.us.debian.org/debian/dists/stretch/main/installer-armhf/current/images/netboot/initrd.gz`    

Start your new virtual system   
`qemu-system-arm -M virt -m 1024 \
  -kernel vmlinuz \
  -initrd initrd.gz \
  -drive if=none,file=hda.qcow2,format=qcow2,id=hd \
  -device virtio-blk-device,drive=hd \
  -netdev user,id=mynet \
  -device virtio-net-device,netdev=mynet \
  -nographic -no-reboot`

Follow the installation instruction just as you would on a normal device until you reach the 'Bootloader could not be installed' warning.

Press continue and select 'Continue without bootloader' on the upcoming navigation panel.

The rest of the installation should go on without further obstacles from this point. QEMU will close itself afterwards.

Extract the built vmlinuz and initrd.img files

`virt-copy-out -a hda.qcow2 /boot/vmlinuz-4.9.0-8-armmp-lpae .`
`virt-copy-out -a hda.qcow2 /boot/initrd.img-4.9.0-8-armmp-lpae .`

Boot the newly installed system like this

`qemu-system-arm -M virt -m 1024 \
  -kernel vmlinuz-4.9.0-8-armmp-lpae \
  -initrd initrd.img-4.9.0-8-armmp-lpae \
  -append 'root=/dev/vda2' \
  -drive if=none,file=hda.qcow2,format=qcow2,id=hd \
  -device virtio-blk-device,drive=hd \
  -netdev user,id=mynet \
  -device virtio-net-device,netdev=mynet \
  -nographic`


#### Step 1: Setting up ROS for armhf
At the time writing our only option that won't require building ROS from source is using Ubuntu Bionic as host system.    
Please follow the [installation instructions](https://wiki.ros.org/melodic/Installation/Ubuntu) featured on the ROS wiki.

Additional tips:
* In case `rosdep install` is not able to detect your operating system, please run the command again like this (overwriting the OS identifier)
`rosdep install --from-paths src --ignore-src --rosdistro melodic -y --os=debian:stretch`

* Since the package `sbcl` has no installation candidate for Debian on armhf architecture, you will have to install the generic linux binaries offered on [sbcl.org](http://www.sbcl.org/platform-table.html).
Download the current armhf binaries and extract it via 
`bzip2 -cd sbcl-1.x.xx-armhf-linux-binary.tar.bz2 | tar xvf -`. Install it with
`./sbcl-1.x.xx-armhf-linux/install.sh.` Run the `rosdep install` command again with the `--skip-keys='sbcl'` option appended. (Tested with sbcl version 1.4.11)

#### Step 2: Building the required libraries
Instructions found in [Building SVO with ROS on ODROID C0](https://github.com/ovgu-FINken/FINken-EYE/wiki/Building-SVO-with-ROS-on-ODROID-C0).

Additional tips:
* If there is still no available installation candidate for `libqglviewer-dev` (referred to as `libqglviewer-qt4-dev` on the wiki) on armhf Stretch, follow the instructions [here](https://unix.stackexchange.com/questions/60555/debian-is-it-possible-safe-to-install-packages-from-an-older-version-of-the-rep) to install a working version from the jessie stable repository.
* In case ros commands are unable to parse package manifests, check your installed libtinyxml2 version and install it directly from source ([https://github.com/mikaelarguedas/tinyxml2/tree/4.0.1-patch](https://github.com/mikaelarguedas/tinyxml2/tree/4.0.1-patch)).

#### Step 3:


### Using Cross-Compilation for the Build process
Current issues:
* SVO won't build properly in catkin workspace (probably due to ROS not being built for ARM)
* Sophos library linking issues when building with CMake only (Possible solution: needs to be in different folder)


The following steps are largely based on the build instructions for [Building SVO with ROS on ODROID C0](https://github.com/ovgu-FINken/FINken-EYE/wiki/Building-SVO-with-ROS-on-ODROID-C0) with the difference of using armhf as the desired target architecture.

In order to set the correct flags in the CMake files for ARM processors (e.g., NEON flags), we introduced an environment variable that must be set.   
Type export ARM_ARCHITECTURE=True in your console before compilation or save it permanently in your .bashrc file

#### Step 1: