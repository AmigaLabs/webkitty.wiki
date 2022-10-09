For our development environment we are almost forced to use a cross compiler for the following reasons:
1. Faster to build, by using powerful multi-core machines
2. We are going to build a CI/CD pipeline to make automated builds
3. Using better and more complete IDEs that fit better the needs of each developer
4. Compatible systems can be build anywhere

## Docker
If you prefer using Docker images we use the images at 
https://hub.docker.com/repository/docker/walkero/amigagccondocker

Those are build with the latest 54.16 SDK and the new clib2 developed and maintained by afxgroup at 
https://github.com/afxgroup/clib2

In our repository there will be a way to run a docker container that builds the webkit engine and exports all the files in a folder. 
This is a WIP and updates will come as soon as they are ready and tested.

## System setup
If you prefer to use your system to compile the WebKit engine for AmigaOS 4, we recommend using Unix based system, like Linux.
The way we build our Docker images is available at 
https://github.com/walkero-gr/AmigaGCConDocker

* At the file `base/Dockerfile` the building of our cross compilers is available
* At the file `sdk/Dockerfile` the building of our sdk folder with all the necessary libraries is presented
* At the file `gcc/Dockerfile` the creation of the gcc final setup is available

A more detailed list of steps will be shared in this page during the development of the project