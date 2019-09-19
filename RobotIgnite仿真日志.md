9.17
仿真小车
在webshell [1]中启动再停止  还需在[2]继续停止
Even after terminating the command with Ctrl+C, the robot will still keep moving. This is because the robot will keep listening to the last message that you published on the topic.

What you've actually done is to launch a Publisher, which is a ROS program that writes a message into a topic, in this case into the /cmd_vel topic

laser readings

应该搞点实物图片。

9.19
Shell is the tool that allows you to communicate with the Linux system in order to tell it what to do (by sending commands)，真的从头开始学起，从linux系统的运作开始。

bash script  的文件是 .sh  （有点像.exe）

在终端中的复制不是ctrl+c 不过在其他地方仍然是

cd /home/user/catkin_ws/src/linux_course_files/move_bb8_pkg/src/
In the example above, the command you executed has taken you directly to the folder named src, passing though many different folders on its way (user, catkin_ws, src, linux_course_files, move_bb8_pkg...).
在上面的示例中，您执行的命令将您直接带到名为src的文件夹，在途中传递了许多不同的文件夹（user，catkin_ws，src，linux_course_files，move_bb8_pkg ...）

bb8还在转，没停下，

/home/user = ~/

要耐心地读一读命令地具体意思，简单的步骤也练习