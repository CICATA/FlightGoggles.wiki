Para utilizar ROS en Python es necesario utilizar Python 2, para cambiar la version de python sin afectar a otros usuarios se puede agregar la siguiente linea al final del archivo ~/.bashrc de cada usuario
https://answers.ros.org/question/87866/how-to-edit-the-bashrc-file/

`alias python='/usr/bin/python2.7'`

Para correr ROS con MavLink, que ya esta instalado en la computadora Exxact se debe activar el entorno jupyterhub 

`source activate jupyterhub` o `conda activate jupyterhub`

y activar el motor de MAVROS con

`roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"`

Para crear un paquete de ros se utiliza el siguiente comando

`catkin_create_pkg simulator flightgoggles keyboard mav_msgs mavlink mavros roscpp rospy sensor_msgs std_msgs tf universal_teleop`

Para inicial el simulador FlightGoggles, utilizamos el siguiente comando desde nuestro espacio de trabajo de catkin

`roslaunch flightgoggles core.launch use_external_renderer:=1`

Para reiniciar el estado del drone simulado en caso de choque, publicamos un mensaje vacio en el topic takeoff
con el siguiente comando


`rostopic pub /uav/input/takeoff std_msgs/Empty`


Para compilar los paquetes escritos en c++:

`cd /data/ROS/catkin_ws/`

`catkin clean`

`catkin build`

`source devel/setup.bash`


Para correr FlightGoggles desde la cuenta de cada quien
`echo "source /data/ROS/catkin_ws/devel/setup.bash" >> ~/.bashrc`

`echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`

`echo "alias python='/usr/bin/python2.7'" >> ~/.bashrc`

`source ~/.bashrc`

`source activate jupyterhub`

`source /data/ROS/catkin_ws/devel/setup.bash`

`roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"`



(mi teclado no tiene tilde)