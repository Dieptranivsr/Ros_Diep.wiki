![image](https://user-images.githubusercontent.com/69444682/125961808-a0372e97-9010-4357-bcdc-616e839f3afa.png)

* You must install the latest GCC version on Ubuntu

** Exp
Install GCC 8 on Ubuntu 18.04 - Ros Melodic

```shell
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test
$ sudo apt-get update
$ sudo apt-get install gcc-8 g++-8
$ gcc-8 --version
```
```shell
$ cd PATH_TO/AirSim/ros
$ catkin build airsim_tutorial_pkgs -DCMAKE_C_COMPILER=gcc-8 -DCMAKE_CXX_COMPILER=g++-8
```