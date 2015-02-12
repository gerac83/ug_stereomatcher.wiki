# Tutorial: Running the ug_stereomatcher ROS package

## Introduction
The ug_stereomatcher ROS package comprises the University of Glasgow GPU stereo matcher and nodes to compute point clouds from disparity maps in full resolution and foveated modes. Both operational modes:

* **Full resolution:** Compute disparity maps over a image pyramid at full resolution in 10 seconds on 16MP RGB images
* **Foveated resolution:** Compute foveated disparity maps for each level on the pyramid in 3 seconds on 16MP RGB images with a fixed fovea size of 615 by 407 ([More info about foveated imaging](http://en.wikipedia.org/wiki/Foveated_imaging))

The operational mode is set on the ROS parameter server. The `foveated` parameter can take either `0` for full resolution and `1` for foveated mode.

In order to run the stereo matching and point cloud computation nodes, it is required to publish a pair of stereo images on the topics:

* `input_left_image` [[sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)], and;
* `input_right_image` [[sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)]

together with camera calibration parameters for each camera/image on the topics:

* `camera_info_left` [[sensor_msgs/CameraInfo](http://docs.ros.org/api/sensor_msgs/html/msg/CameraInfo.html)], and;
* `camera_info_right` [[sensor_msgs/CameraInfo](http://docs.ros.org/api/sensor_msgs/html/msg/CameraInfo.html)]

By default, camera calibration parameters in ug_stereomatcher are located in [ug_stereomatcher/calibrations/](https://github.com/gerac83/ug_stereomatcher/tree/master/calibrations). Paths to the calibration parameters are defined in the parameter server with following names:

* `camera_info_url_left`
* `camera_info_url_right`

## Publishing images
[publish_images.cpp](https://github.com/gerac83/ug_stereomatcher/blob/master/src/utils/publish_images.cpp) is an example on how to publish a pair of stereo images and camera calibration files on the topics described above. This node reads the image list provided in [input_images_models.xml](https://github.com/gerac83/ug_stereomatcher/blob/master/src/utils/input_images.xml). This XML file must contain a list of the image-pairs used to generate the disparity maps. This file should look similar to the example below:

```xml
<?xml version="1.0"?>
<opencv_storage>
<!-- List images by pairs, e.g.
	 left1.tif
	 right1.tif
	 left2.tif
	 right2.tif
	 ...
	 leftn.tif
	 rightn.tif
 -->
<images>
/path/to/image/1_Left.tif
/path/to/image/1_Right.tif
/path/to/image/2_Left.tif
/path/to/image/2_Right.tif
</images>
</opencv_storage>
```

**NOTE:** Paths to images should be absolute!

## Launch files

ug_stereomatcher already provides a launch file example using publish_images.cpp for each operational mode. These can be found in [ug_stereomatcher/launch/](https://github.com/gerac83/ug_stereomatcher/tree/master/launch). A brief description of each launch file is given below.

### stereo_nodes.launch
[stereo_nodes.launch](https://github.com/gerac83/ug_stereomatcher/blob/master/launch/stereo_nodes.launch) - launches the full-resolution stereo matcher, point cloud and publish image nodes. Disparity maps are published to the topics
* output_disparityH [[stereo_msgs/DisparityImage](http://docs.ros.org/api/stereo_msgs/html/msg/DisparityImage.html)] - Horizontal disparity map
* output_disparityV [[stereo_msgs/DisparityImage](http://docs.ros.org/api/stereo_msgs/html/msg/DisparityImage.html)] - Vertical disparity map
* output_disparityC [[stereo_msgs/DisparityImage](http://docs.ros.org/api/stereo_msgs/html/msg/DisparityImage.html)] - stereo matching confidence map

and a coloured point cloud attached to the left camera reference frame is published to the topic:
* output_pointcloud [[sensor_msgs/PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html)]

### stereo_nodes_foveated.launch
[stereo_nodes_foveated.launch](https://github.com/gerac83/ug_stereomatcher/blob/master/launch/stereo_nodes.launch) - launches the foveated stereo matcher, point cloud and publish image nodes. To select the foveated level required, it is required to define `fovLevel` on the parameter server. `fovLevel` can take values from `0` to `6`. Foveated disparity maps are published to the topics:

* output_stackH [[ug_stereomatcher /foveatedstack.msg](https://github.com/gerac83/ug_stereomatcher/blob/master/msg/foveatedstack.msg)] - Horizontal disparity map
* output_stackH [[ug_stereomatcher /foveatedstack.msg](https://github.com/gerac83/ug_stereomatcher/blob/master/msg/foveatedstack.msg)] - Vertical disparity map
* output_stackH [[ug_stereomatcher /foveatedstack.msg](https://github.com/gerac83/ug_stereomatcher/blob/master/msg/foveatedstack.msg)] - stereo matching confidence map

Foveated disparity maps topics contains a stack of disparity for the last 7 image pyramid levels. For instance, a 16MP foveated disparity map, either vertical or horizontal, is a 1-channel 615 by 2849 pixels. Each level is defined at every 407 pixels; therefore `407 multiplied by 7 equals equals to 2849`. A foveated coloured point cloud attached to the left camera reference frame is published to the topic:
* output_pointcloud [[sensor_msgs/PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html)]

## A session with ug_stereomatcher

In the terminal, one normally will start either of the above launch files. In this example, the full-resolution mode is used. It is assumed that the image list in input_images.xml has been defined previously.

`roslaunch ug_stereomatcher stereo_nodes.launch`

The above will start the stereo matcher, point cloud computation and publish images nodes. It will also set up `foveated` and `fovLevel` accordingly and defined the calibration parameters and image list xml paths. If everything went well and all nodes are running, a matching and point cloud computation can be started by typing in a new terminal:

`rostopic pub -1 acquire_images ug_stereomatcher/CamerasSync '{timeStamp: now, data: full}'`

The above command will publish on the topic `acquire_images` [[ug_stereomatcher/CamerasSync](https://github.com/gerac83/ug_stereomatcher/blob/master/msg/CamerasSync.msg)] the current ROS timestamp for stereo synchronisation and the type of capturing (full or preview). In this packaged, preview mode is irrelevant...

After matching and generating the point cloud, one should get something like the image below (this snapshot is from the CloPeMa robot at the University of Glasgow). However, one can start rviz and add a plugin that listens to the point cloud topic in order to visualise the point cloud (More info [here](http://answers.ros.org/question/41702/how-to-show-point-cloud2-on-rviz/))

![Point cloud in RVIZ](https://raw.githubusercontent.com/wiki/gerac83/ug_stereomatcher/img1.png)