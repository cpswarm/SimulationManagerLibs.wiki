This repository contains the source code of the OSGi dependency bundles used both by Gazebo SM and Stage SM. 
it.ismb.pert.cpswarm.simulation.manager is a library used to implement the SM API in XMPP,
it.ismb.pert.cpswarm-mqttlib is a library for MQTT communication, used by the SMs to pulish the fitness scores calculated during optimization,
all the other projects are extended versions of [ROS-OSGi bundles](https://github.com/ibcn-cloudlet/rososgi).

You can follow this [guide](setup) to setup the environment and this [one](development) to import them in the IDE and modify them. Finally, this [guide](deployment) explains how to deploy the libraries after an update.

This [tutorial](tutorial) explains how to see if the libraries are correctly installed.



