# Clone rapid_pbd

Clone this repository and its messages:
```
cd ~/catkin_ws/src
git clone git@github.com:jstnhuang/rapid_pbd.git
git clone git@github.com:jstnhuang/rapid_pbd_msgs.git
```

# Build the backend
## Backend dependencies

**MongoDB**

Install `pymongo` version 3.4:
```
$ sudo pip install pymongo --upgrade
$ python -c 'import pymongo; print pymongo.version'
3.4.0
```

[This fork](https://github.com/jstnhuang/mongodb_store) of `mongodb_store` is necessary to avoid startup errors (see [strands-project/mongodb_store#196](https://github.com/strands-project/mongodb_store/issues/196)):
```
cd ~/catkin_ws/src
git clone git@github.com:jstnhuang/mongodb_store.git
```

**fetch_ikfast_plugin**

If you are going to use `rapid_pbd` with the Fetch, you should install the Fetch IKFast plugin:
```
mkdir ~/local
cd ~/local
git clone git@github.com:fetchrobotics/fetch_ros.git
cp -r fetch_ros/fetch_ikfast_plugin ~/catkin_ws/src/cse481c/
cd ~/catkin_ws/src/cse481c
catkin build fetch_ikfast_plugin
```

**rosdep**

Get other dependencies through `rosdep`:
```
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src --rosdistro=indigo -y
```

## Build it
```
catkin build rapid_pbd
```

# Frontend
## Build the frontend
**One-time setup**

First, [install Node.js and bower](https://github.com/hcrlab/wiki/blob/master/web_development/installing_node.md).

Then, install Polymer and bower:
```
npm install -g bower polymer-cli
```

Go to the `frontend` folder and run `bower update`:
```
cd frontend
bower update
```

**Development and deployment**

When you are developing, just go to the frontend folder and run `polymer serve`:
```
cd frontend
polymer serve
```

Polymer will tell you the address of the app (usually localhost:8081).

When you are ready to deploy the app, you can compress the website by running the build script:
```
cd frontend
./build.sh
```

The built website will be in `frontend/build/es6-bundled`.
`www` is a symbolic link to this folder.

## Collada file server
In order to see robot meshes in the web interface, you will need to run a Collada file server with cross-origin resource sharing on.

Follow the instructions in [Serving URDFs](https://github.com/hcrlab/wiki/blob/master/web_development/serving_urdf.md), ignoring the "In production" section.

# Mock point clouds
When running Rapid PbD in simulation, the system expects point clouds to be published to the `/mock_point_cloud` topic.
This allows you to try out different perception scenarios without having to change the Gazebo world.

You will need to write your own code to save point clouds in the `base_link` frame and publish them to `/mock_point_cloud`.
Or, you can use the [CSE 481C](https://github.com/cse481sp17/cse481c) class code:
```
cd ~/catkin_ws/src
git clone git@github.com:cse481sp17/cse481c.git
catkin build
rosrun perception save_cloud NAME.bag
rosrun applications publish_saved_cloud NAME.bag
```