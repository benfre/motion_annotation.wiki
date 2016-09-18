Image annotation utility
====

a few utility program for annotation of images. 

### Build
Build linux. requirement: git gcc cmake opencv boost

    git clone https://github.com/benfre/motion_annotation.git

    cd motion_annotation
    mkdir build
    cd build
    cmake ..
    make

### Build Windows
requirements:  Visual Studio 2015, CMake, OpenCV, Boost

Steps:
* Clone source
* Create build folder
* open CMake GUI, source path and build path.
* provide opencv and boost library paths
* configure and generate
* open solution in VC and build

### Use
program motion_annotation use subfolder '/images' to the path
    ./motion_annotation path/to/images/ path/to/log/file

### TO do

1. add program annotate videos (motion_annotation only takes images from image input folder)
2. add object class to choose from
3. display text information of bounding boxes and object classes
4. quick move in images and frames of video (play, pause, speed up, speed down, reverse...)
5. write scripts (python) to extract small images from original images and bounding boxes


### support

the repo is fork from [sthoduka](https://github.com/sthoduka/motion_annotation). 
create issues if you have problems.