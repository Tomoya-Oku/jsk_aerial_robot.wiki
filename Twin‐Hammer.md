# Repository
* Original by Kaneko-san: [GitHub - koutarou-kaneko/jsk_aerial_robot](https://github.com/koutarou-kaneko/jsk_aerial_robot/tree/master)
* Trigger-System (Robot Symposia 2026) by Oku
  * [GitHub - tomoya-oku/jsk_aerial_robot](https://github.com/Tomoya-Oku/jsk_aerial_robot)
  * [GitHub - tomoya-oku/Trigger-System](https://github.com/Tomoya-Oku/Trigger-System)

# Documentation Slide
https://docs.google.com/presentation/d/1DtdsHedKMHNDl5TLHX3PosWdFFQkuKvJHQFCpLpv3gM/edit?slide=id.p#slide=id.p

# Servo Calibration

# Terminal Separation
See “tmux” section

# Experiment Procedure
- Experiment procedure is written on document slide, but details is here.
- Be careful not to forget to record (rosbag and video). Rosbag command is below. (**Recommend**: you should rename ($ mv) .bag file as you can remember what the experiment was for.)
$ rosbag record -a

## Simulation
1. Power Settings
    1. Connect Power Supply cable to the device (Twin-Hammer)
    2. Set voltage and current of Power Supply
        1. Push “Preset” button
        2. Set voltage as **25.20 V**, and current as **60.0 A**
        3. Push “Preset” button again, then you can apply it and exit
    3. Confirm the emergency stopping button works properly
        1. Push “Func” button
        2. Set 11 function as “1”
        (if it is set as “0”, the emergency-stopping button doesn’t work)
        3. Push “Func” button again, then you can apply it and exit
    4. Turn the emergency-stopping button to turn on
    5. If Twin-Hammer beeps, check wires
    (It happens short-out between wires makes max-powered rotation of a rotor, so **be careful**)
2. Check mocap: “Twin-Hammer”
3. SSH Connection to Twin-Hammer’s VIM4 Khadas
    1. [khadas] $ ssh [[khadas@192.168.1.41](mailto:khadas@192.168.1.41)](mailto:khadas@192.168.1.41)
    2. Enter the password “khadas”
    3. [khadas] $ rossetmaster <Your Master PC’s IP address>
    4. [khadas] $ rossetip
    
    You can make alias of $rossetmaster and $rossetip
   
4. Run roscore on your master PC
$ roscore
5. Run Twin-Hammer’s bringup.launch on VIM4
(Basically, “bringup” is executed in onboard-PC)
[khadas] $ roslaunch twin_hammer bringup.launch
6. (optional) If you use Trigger-System, you have to set up Serial-Communication
    
    [khadas] $ rosrun rosserial_python serial_node.py /dev/ttyACM0
    
7. Run Gimbalrotor’s bringup.launch on your master PC
    
    $ roslaunch gimbalrotor bringup.launch real_machine:=false simulation:=true headless:=false airframe:=beetle
    
8. Run keyboard_command.py for Twin-Hammer on your master PC
    
    $ rosrun twin_hammer keyboard_command.py
    
9. Run joystick-controller for gimbalrotor
    1. $ sudo ds4drv
    2. Push “PS (PlayStation)” and “SHARE” button simultaneously until the controller lights.
    3. $ roslaunch aerial_robot_base joy_stick.launch robot_name:=gimbalrotor
10. Run tele-operation and haptics (+Trigger System)
$ roslaunch twin_hammer teleop_haptics_integration.launch
or $ rosrun twin_hammer teleop_haptics_integration.py
11. Enjoy your experiment!
12. When you turn off the power-supply
[khadas] $ sudo shutdown now

## Real-Machine
1. Charge two batteries to 100%
2. Set the batteries on the device (Twin-Hammer)
(You should connect quickly)
3. Connect Power Supply cable to the Robot (ex. gimbalrotor)
4. Power Settings
    1. Set voltage and current of Power Supply
        1. Push “Preset” button
        2. Set voltage as **25.20 V**, and current as **60.0 A**
        3. Push “Preset” button again, then you can apply it and exit
    2. Confirm the emergency stopping button works properly
        1. Push “Func” button
        2. Set 11 function as “1”
        (if it is set as “0”, the emergency-stopping button doesn’t work)
        3. Push “Func” button again, then you can apply it and exit
    3. Turn the emergency-stopping button to turn on
    4. If Twin-Hammer beeps, check wires
    (It happens short-out between wires makes max-powered rotation of a rotor, so **be careful**)
5. Check mocap: “Twin-Hammer”
6. SSH Connection to Twin-Hammer’s VIM4 Khadas
    1. [TH-khadas] $ ssh [[khadas@192.168.1.41](mailto:khadas@192.168.1.41)](mailto:khadas@192.168.1.41)
    2. Enter the password “khadas”
    3. [TH-khadas] $ rossetmaster <Your Master PC’s IP address>
    4. [TH-khadas] $ rossetip
    
    You can make alias of $rossetmaster and $rossetip
    
7. SSH Connection to Robot’s VIM4 Khadas (ex. gimbalrotor)
    1. [R-khadas] $ ssh [[khadas@192.168.1](mailto:khadas@192.168.1.41)](mailto:khadas@192.168.1.41).192
    2. Enter the password “khadas”
    3. [R-khadas] $ rossetmaster <Your Master PC’s IP address>
    4. [R-khadas] $ rossetip
    
    You can make alias of $rossetmaster and $rossetip as well
    
8. Run roscore on your master PC
$ roscore
9. Run Twin-Hammer’s bringup.launch on VIM4
(Basically, “bringup” is executed in onboard-PC)
[TH-khadas] $ roslaunch twin_hammer bringup.launch
10. (optional) If you use Trigger-System, you have to set up Serial-Communication
    
    [TH-khadas] $ rosrun rosserial_python serial_node.py /dev/ttyACM0
    
11. Run Gimbalrotor’s bringup.launch on your master PC
    
    [R-khadas] $ roslaunch gimbalrotor bringup.launch airframe:=beetle
    
12. Run Gimbalrotor’s force sensor node
[R-khadas] $ roslaunch cfs_sensor cfs_sensor.launch type:=**CFS018CA201U**
(type is depend on a sensor’s kind)
    
    $ rosservice call /cfs_sensor_calib “{}”
    
13. Calibrate force sensor
    1. Type (NOT send) $ rostopic pub -1 /servo/target_states
    2. Enter TAB, then args will come up
    3. Set args as below in place of “binary”
        1. index:[i],  i=motor number
        (You can identify what number motors have by tracing “DYNAMIXEL” wires or use LED by rqt)
        (Order of number is TOP-BOTTOM-TOP-BOTTOM)
        2. angles: [2047]
        (2047 is corresponded with 180 deg)
        (0 or 4095 is shortly dangerous)
14. Run keyboard_command.py for Twin-Hammer on your master PC
    
    $ rosrun twin_hammer keyboard_command.py
    
15. Run joystick-controller for gimbalrotor
    1. $ sudo ds4drv
    2. Push “PS (PlayStation)” and “SHARE” button simultaneously until the controller lights.
    3. $ roslaunch aerial_robot_base joy_stick.launch robot_name:=gimbalrotor
16. Run tele-operation and haptics (+Trigger System)
$ roslaunch twin_hammer teleop_haptics_integration.launch
or $ rosrun twin_hammer teleop_haptics_integration.py
17. Enjoy your experiment!
18. When you turn off the power-supply
[TH-khadas] $ sudo shutdown now
[R-khadas] $ sudo shutdown now

# Trigger Commands
- **Single Push**: Switching control (ON/OFF)
- **Double Push**: Robot Flight Control (Arming→Takeoff→Landing)
- **Triple Push**: Switching tele-operation mode (POS mode / VEL mode)
- **Long Push**: Device Flight Control (Arming→Takeoff→Landing)

# Debug Commands
- See “rostopic” section in [[ROS](https://www.notion.so/ROS-1c9f43ea258c8011b2eef3aa0ade0f32?pvs=21)](https://www.notion.so/ROS-1c9f43ea258c8011b2eef3aa0ade0f32?pvs=21).
Especially, you can check force sensor output by following command
$ rostopic echo /cfs/data
- Plotjuggler: Visualize Rosbag data
$ rosrun plotjuggler plotjuggler