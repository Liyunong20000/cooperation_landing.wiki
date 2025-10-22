Qilin is the a Unitree go1 quadruped robot.
After booting the robot, you need to wait for initialization. It will be about 3 minutes.

# Teleoperation for locomotion:
About keyboard control keys: **[this page](https://github.com/Liyunong20000/cooperation_landing/blob/develop/xuanwu_bricks/scripts/keyboard_control.py)**
```bash
$ rosrun cooperation_landing keyboard_control.py
```

# Communication with aerial robot:
Please run this command in VIM4 which is connected with ground robot via Ethernet.
```bash
$ roslaunch cooperation_landing GR2UAV.launch
```
