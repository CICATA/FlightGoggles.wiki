cd ~/catkin_ws/
catkin clean
catkin build
source devel/setup.bash



rostopic pub /uav/collision std_msgs/Empty
             /uav/collision std_msgs/Empty

rostopic pub /uav/collision std_msgs/Empty


rostopic pub /uav/input/takeoff std_msgs/Empty
             /uav/input/takeoff

rostopic echo /mavros/state

 roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"


rostopic echo /mavros/local_position/pose


[ERROR] [1563466603.880796466]: Client [/offblistener_12872_1563466603721] wants topic /mavros/local_position/pose to have datatype/md5sum [mavros_msgs/State/63d9a29b6abd9e0beeba06109556d062], but our version has [geometry_msgs/PoseStamped/d3812c3cbc69362b77dc0b19b345f8f5]. Dropping connection.

rosrun topic_tools throttle messages /bounding_box_camera/RGB 1 /bounding_box_camera/RGB_slow


throttle messages <intopic> <msgs_per_sec> [outtopic]

roslaunch flightgoggles core.launch use_external_renderer:=1

control
roslaunch flightgoggles teleopExample.launch use_external_renderer:=1

make px4_sitl gazebo_solo


EN casd de que de error de impor ros_pkgs
export PYTHONPATH=$PYTHONPATH:/usr/lib/python2.7/dist-packages

