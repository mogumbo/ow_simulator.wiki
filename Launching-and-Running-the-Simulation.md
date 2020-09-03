To run OceanWATERS, execute the following command:
roslaunch ow europa_terminator_workspace.launch
this will result in the production of a fair amount of console output as well as display of rqt_gui, RViz, and Gazebo windows that are useful for debugging and system understanding. The rqt_gui tool provides a customizable GUI for inspecting inter-process messaging and viewing simulated camera images. RViz provides interactive 3D visualization showing planned lander arm trajectories and executed arm trajectories, and the Gazebo GUI provides interactive 3D visualization of the lander operating within the planetary surface environment. 

# System Introspection
ROS inter-process communication is in the form of messages published and subscribed to on named channels, or topics, in ROS terminology. In addition to topics, ROS implements concepts of services and actions. Processes communicating via ROS topics, `services`, or `actions` are referred to as `nodes`.

ROS provides a number of tools in addition to rqt_gui for monitoring message traffic as well as understanding system configuration and node connectivity. The following command:
rosnode list
will list all running nodes. The rostopic command-line tool provides a means of interacting with the ROS topics of a running network of ROS nodes. For example:
rostopic list
will list the current active topics, and:
rostopic echo /topic_name
will display messages published to the /topic_name topic. The rostopic tool also provides the capability to manually publish a message on a topic. Similar to rostopic, the rosservice command line tool provides information on active services. For example:
rosservice list
will list current active services. The rqt_gui tool can display a graph of ROS nodes with topics, this facility is also available in the standalone rqt_graph tool.

# Event Logging
Event logging in OceanWATERS utilizes ROS's existing logging capabilities. During runtime the ROS topic rosout_agg provides an aggregated feed of all events logged by OceanWATERS nodes, and this feed can provide moment-to-moment updates on events as they occur in the simulation.
The GUI rqt_console can be used during runtime to view logged events as they are published, and events can be filtered by verbosity level.
Each simulation run will generate a rosout.log that contains, in text format, the aggregated feed in its entirety. The rosout.log for the most recently ran simulation can be found inside the ~/.ros/log/latest directory, or if you've set the ROS_HOME environment variable it can be found in $ROS_HOME/log/latest. 

# Data Recording
Recording of any other type of ROS message (images, joint angles, ect.) can be accomplished in OceanWATERS with the bag recorder node. In ROS, messages of any type published by a topic can be recorded to a bag file, which can then be played back in sequence using either rosbag play from the command line or with the rqt_bag GUI. The data contained in the bag file can also be analyzed or even modified using the rosbag C++ and Python APIs.
To record a bag file in OceanWATERS the configuration files located in ow_simulator/ow_bag_recorder/config should be set to the desired recording settings. The bag recorder node will save messages published by any topic listed in topics.yaml. The other configuration file, options.yaml, contains options to customize the operation of the bag recorder node. A complete description of these options can be found in the ow_simulator/ow_bag_recorder/README.md file. 
Once configuration files are set, launch the simulation using the method described in 2.3 only set the record_bag flag to true.
roslaunch ow europa_terminator_workspace.launch record_bag:=true
A file with the extension ".bag.active" should now appear in your ~/.ros directory, or $ROS_HOME. When the simulation ends, this file's extension will be changed to ".bag" and can now be analyzed or played back using the ROS utilities described above. 
Note that setting the options record_all and node to a value that's not their default will override the topic list in topics.yaml. 