Once you have used the web interface to create a Rapid PbD program, you can execute it through an [actionlib](https://wiki.ros.org/actionlib) interface.
Once [Rapid PbD is running](Running-Rapid-PbD), execute a program by name or database ID with the [ExecuteProgram](https://github.com/jstnhuang/rapid_pbd_msgs/blob/indigo-devel/action/ExecuteProgram.action) action.
The name of the action server is `rapid_pbd/execute_program_action`.

Here is a simple Python example of running the action named "Study start":
```py
#! /usr/bin/env python
  
from rapid_pbd_msgs.msg import ExecuteProgramGoal
from rapid_pbd_msgs.msg import ExecuteProgramAction
import actionlib
import rospy

def main():
    rospy.init_node('test')
    goal = ExecuteProgramGoal()
    goal.name = 'Study start'
    client = actionlib.SimpleActionClient('rapid_pbd/execute_program_action', ExecuteProgramAction)
    client.wait_for_server()
    client.send_goal_and_wait(goal)
    print 'done'


if __name__ == '__main__':
    main()
```

The system will halt the program execution if there is an error, and it will return an error code in the action result.
The action feedback message contains the step number that is currently executing.
Preempting or canceling the action will halt all movements.

## Scaling the velocity
To scale the velocity, change the parameters max_vel_scale and/or max_acc_scale to a number between 0 and 1.
```
rosparam set rapid_pbd/max_vel_scale 0.5
```