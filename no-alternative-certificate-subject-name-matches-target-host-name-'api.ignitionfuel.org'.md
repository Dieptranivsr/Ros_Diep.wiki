After run 'make px4_sitl_default gazebo' for the first time, appear ERROR
![image](https://user-images.githubusercontent.com/69444682/124906418-3dc02300-e011-11eb-8e00-e2db711000b0.png)


# Fix Gazebo error

Open ~/.ignition/fuel/config.yaml, replace
```
api.ignitionfuel.org
```
with 
```
fuel.ignitionrobotics.org
```
![image](https://user-images.githubusercontent.com/69444682/124906547-60523c00-e011-11eb-90f5-10ee0103f655.png)
