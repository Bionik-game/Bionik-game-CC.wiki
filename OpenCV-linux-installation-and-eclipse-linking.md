All informations needed can be found here _http://docs.opencv.org/doc/tutorials/introduction/linux_install/linux_install.html_

## Installing required packages ##
To install needed packages copy these commands to terminal:

_[**compiler**] sudo apt-get install build-essential_

_[**required**] sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev_

_[optional] sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev_


## Getting OpenCV ##
It is easy to just clone OpenCV git repository via these commands:
_cd ~/<my_working _directory>_

_git clone https://github.com/Itseez/opencv.git_


You can also download it from Sourceforge.

## Building OpenCV ##
Create a folder where you want to store the generated files and binaries.
Use these commands to generate makefiles with cmake:

_cd ~/opencv_

_mkdir release_

_cd release_

_cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local .._


Enter the directory with generated files and make:

_make_

_sudo make install_

# Linking eclipse project with libraries #

Go to **Project** -> **Properties** -> **C/C++ Build** -> **Settings** -> **Tool Settings**

In **GCC C++ Compiler ** select **Includes**. Add a new path: _/usr/local/include_

Then select **GCC C++ Linker** and **Libraries**. 

In the lower field add a search path: _/usr/local/lib_

In the upper field add separately these libraries (I added more than needed for future development):

opencv_core ; opencv_imgproc ; opencv_imgcodecs ; opencv_highgui ; opencv_video ; opencv_videoio ;

## Other issues ##

I also run into a problem when compiling the project. It is solved here
 http://stackoverflow.com/questions/27907343/error-while-loading-shared-libraries-libopencv-core-so-3-0