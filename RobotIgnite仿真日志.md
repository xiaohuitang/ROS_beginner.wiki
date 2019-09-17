9.17
仿真小车
在webshell [1]中启动再停止  还需在[2]继续停止
Even after terminating the command with Ctrl+C, the robot will still keep moving. This is because the robot will keep listening to the last message that you published on the topic.

What you've actually done is to launch a Publisher, which is a ROS program that writes a message into a topic, in this case into the /cmd_vel topic

laser readings

应该搞点实物图片。