# Welcome to the MacBot Wiki! 

![mbot_rviz](images/mbot_rviz.png)

Documentation migration is currently a WIP. Refer to below or sidebar for pages.

***
## SSH
When SSHing into the MacBot Jetson, make sure to use the `-X` flag. This is to ensure local X server displays UI changes. Commands are sent via encrypted SSH from remote to local and can be displayed.

```
ssh -X macbot@192.168.1.XX
```

## Main Content
Navigation
* [[Mapping|mapping]]
* [[Path Planning|path-planning]]

## Transform (TF) Tree Setup
The TF tree for MacBot is shown below for a typical navigation / path planning setup. A [PDF of the tree](files/frames.pdf) is also available. While most static links in the tree are defined by the `robot_state_publisher`, there are a few exceptions.

* `map` &rarr; `odom` : Published by the `amcl` node for robot localization.
* `odom` &rarr; `base_link` : Published by the `laser_scan_matcher` node for pose estimation.
* `base_link` &rarr; `right_wheel` : Published by the `tf_broadcaster.py` node for visual wheel rotations (no odometry).
* `base_link` &rarr; `left_wheel` : Published by the `tf_broadcaster.py` node for visual wheel rotations (no odometry).

![mbot_rviz](images/tf_tree.png)