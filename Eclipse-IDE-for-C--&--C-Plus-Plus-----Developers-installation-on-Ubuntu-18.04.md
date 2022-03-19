In this tutorial you will learn how to install the latest version of Eclipse IDE for C/C++ Developers on Ubuntu 18.04 Focal Fossa Linux Desktop step by step instructions
- STEP 1 : Eclipse IDE requires Java JRE as a prerequisite. Therefore, our first step is to install default-jre package. To do so run the bellow command:
```shell
$ sudo apt install default-jre
```
![image](https://user-images.githubusercontent.com/69444682/124952211-39f6c580-e03e-11eb-8a9a-9890c2183789.png)
Furthermore, confirm that your system has G++ the C++ compilers installed.
- STEP 2 : Navigate to the official [Eclipse website](https://www.eclipse.org/downloads/packages/) and download the 64-bit Eclipse IDE for C/C++ Developers package.
![image](https://user-images.githubusercontent.com/69444682/124952257-4844e180-e03e-11eb-83ce-1d6bcafaea63.png)
- STEP 3 : Extract the Eclipse package downloaded in the previous step. Here we assume that the package has been downloaded into the Downloads directory.

Extract the package into the /opt directory:
```shell
$ sudo tar xf eclipse-cpp-2021-06-R-linux-gtk-x86_64.tar.gz -C /opt
```
Once the package has been extracted create a symbolic link to the /opt/eclipse/eclipse executable binary:
```shell
$ sudo ln -s /opt/eclipse/eclipse /usr/local/bin/
```
![image](https://user-images.githubusercontent.com/69444682/124952634-9ce85c80-e03e-11eb-8004-8c32a14e618d.png)
Extract Eclipse IDE package and link to executable binary.
From now on you should be able to start the Eclipse IDE simply by execution of the bellow command:
```shell
$ eclipse
```
![image](https://user-images.githubusercontent.com/69444682/124952772-b8536780-e03e-11eb-9537-b1258d211e66.png)
Start Eclipse IDE for C/C++ Developers from command line
- STEP 4 :
(optional) Create Eclipse IDE for C/C++ Developers desktop launcher. As an administrator create a new file called /usr/share/applications/eclipse.desktop using any text editor eg. nano:
```shell
$ sudo nano /usr/share/applications/eclipse.desktop
```
and insert the following code:
```txt
[Desktop Entry]
Version = 2021‑06
Type = Application
Terminal = false
Name = Eclipse C/C++
Exec = /usr/local/bin/eclipse
Icon = /opt/eclipse/icon.xpm
Categories = Application;
```
![image](https://user-images.githubusercontent.com/69444682/124953534-72e36a00-e03f-11eb-94dc-2132010aba76.png)
Creating Eclipse IDE desktop launcher
![image](https://user-images.githubusercontent.com/69444682/124953597-80005900-e03f-11eb-9be3-e288b4f2e7b3.png)
Once the Eclipse IDE desktop launcher is ready you can start the the Eclipse IDE by searching the top left Activities menu.
- STEP 5 : ![image](https://user-images.githubusercontent.com/69444682/124953864-b6d66f00-e03f-11eb-83eb-051c9ec2f39d.png)
Once you start the Eclipse IDE for C/C++ Developers application select your work space.
![image](https://user-images.githubusercontent.com/69444682/124953876-b9d15f80-e03f-11eb-84b2-a85332832053.png)
Navigate to File-->New-->C/C++ Project to create a new C/C++ project.
