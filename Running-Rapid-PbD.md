To run with a simulated robot, follow the steps below.

# Running with a simulated robot
**Run the simulation**
- [ ] `roscore`
- [ ] Run the simulator:
  - If using PR2: `roslaunch pr2_gazebo pr2_empty_world.launch`
  - If using Fetch: `roslaunch fetch_gazebo playground.launch`
  - If using Baxter: 
    ```
    roslaunch baxter_gazebo baxter_world.launch
    and in a separate tab:
    rosrun baxter_tools enable_robot.py -e
    rosrun baxter_interface gripper_action_server.py &
    rosrun baxter_interface joint_trajectory_action_server.py -l both &
    rosrun baxter_interface head_action_server.py
    ```

- [ ] Websocket and TF republisher: `roslaunch rapid_pbd web_prereqs.launch`
- [ ] Run MoveIt
  - If using PR2: `roslaunch rapid_pbd pr2_moveit.launch`
  - If using Fetch with IKFast plugin (recommended): `roslaunch rapid_pbd fetch_moveit.launch`
  - If using Fetch and not using the IKFast plugin (not recommended): `roslaunch fetch_moveit_config move_group.launch`
  - If using Baxter: `roslaunch baxter_moveit_config move_group.launch right_electric_gripper:=true left_electric_gripper:=true`
- [ ] Run Collada server on `localhost:8001`
  ```
  cd ~/local/collada
  caddy
  ```
- [ ] Publish a point cloud to `/mock_point_cloud`: `rosrun applications publish_saved_cloud.py ~/data/objects.bag`

**Run Rapid PbD**
- [ ] Start the program executor
  - If using PR2: `roslaunch rapid_pbd pr2.launch sim:=true --screen`
  - If using Fetch: `roslaunch rapid_pbd fetch.launch sim:=true --screen`
  - If using Baxter: `roslaunch rapid_pbd baxter.launch sim:=true --screen`
    If using a depth camera, we recommend customizing baxter.launch. Edit camera_frame, point_cloud_topic, depth_topic, color_topic, and world_to_camera transform.
- [ ] Start the editor
  - If using PR2: `roslaunch rapid_pbd editor.launch robot:=pr2 --screen`
  - If using Fetch: `roslaunch rapid_pbd editor.launch robot:=fetch --screen`
  - If using Baxter: `roslaunch rapid_pbd editor.launch robot:=baxter --screen`
- [ ] Run the frontend
  - If developing or using rapid_pbd from source:
    ```
    cd rapid_pbd/frontend
    polymer serve
    ```
    Go to http://localhost:8081 to see the frontend
  - If using installed version of rapid_pbd:
    ```
    roslaunch rapid_pbd open_frontend.launch
    ```

# Running on a real robot
To run Rapid PbD on a real robot, follow the same steps as above, but make changes according to your robot's configuration.
For example, some robots in the HCR Lab automatically run the websocket server, MoveIt, etc.
Additionally, the point cloud topic names may be different in simulation.

On the PR2, if `robot_pose_ekf` publishes a tilted transform between `odom_combined` and `base_footprint`, MoveIt will incorrectly calculate inverse kinematics.
Using the MoveIt configuration that comes with `rapid_pbd` will solve this problem: `roslaunch rapid_pbd pr2_moveit.launch`.
If you want to use a different MoveIt configuration, the solution in general is to comment out the virtual joint in the PR2 SRDF.
Note, however, that doing so will make it impossible to do whole-body planning.