In this tutorial you will learn how to install the latest version of Eclipse IDE for C/C++ Developers on Ubuntu 18.04 Focal Fossa Linux Desktop step by step instructions
- STEP 1 : Eclipse IDE requires Java JRE as a prerequisite. Therefore, our first step is to install default-jre package. To do so run the bellow command:
```
$ sudo apt install default-jre
```
![image](https://user-images.githubusercontent.com/69444682/124952211-39f6c580-e03e-11eb-8a9a-9890c2183789.png)
Furthermore, confirm that your system has G++ the C++ compilers installed.
- STEP 2 : Navigate to the official Eclipse website and download the 64-bit Eclipse IDE for C/C++ Developers package.
- STEP 3 : Extract the Eclipse package downloaded in the previous step. Here we assume that the package has been downloaded into the Downloads directory.

Extract the package into the /opt directory:
```
$ sudo tar xf eclipse-cpp-2021-06-R-linux-gtk-x86_64.tar.gz -C /opt
```
