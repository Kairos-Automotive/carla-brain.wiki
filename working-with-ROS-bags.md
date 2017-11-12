
How to extract data from Udacity provided ROS bags
----------------

I have followed this tutorial:

http://wiki.ros.org/rosbag/Tutorials/Exporting%20image%20and%20video%20data

Put data in `DIR` directory, created the following launch file:

```xml
<launch>
  <node pkg="rosbag" type="play" name="rosbag" args="-d 2 /path/to/udacity_succesful_light_detection.bag"/>
  <node name="image_saver" pkg="image_view" type="image_saver" respawn="false" output="screen">
    <remap from="image" to="/image_raw"/>
  </node>
</launch>
```

And started the process using

```bash
roslaunch export.launch
```

After playing the bag the images were in `~/.ros/frame*.jpg`

For video use the following launch file:

```
<launch>
  <node pkg="rosbag" type="play" name="rosbag" args="-d 2 /home/udacious/dev/capstone/bags/kairos/837755_2017-11-07-13-43-53.bag"/>
  <node name="video_recorder" pkg="image_view" type="video_recorder" respawn="false" output="screen">
    <remap from="image" to="/image_raw"/>
  </node>
</launch>
```

the video will be saved to `~/.ros`
