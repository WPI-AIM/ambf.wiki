### Controlling dVRK Manipulators

This is an example of how to begin using the AMBF Simulator. Let's start by going to the launch file in your local cloned repository. This launch file is located in [`ambf/ambf_models/descriptions/launch`](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/launch.yaml). Let's open up this file in your favorite editors and uncomment the **dVRK Manipulators** while commenting out the other Robots. Your launch file should look like this.

<p align="center">
<img src="https://github.com/WPI-AIM/ambf/wiki/Images/AMBF Launch Config File.png" width="480">
</p>

Again, be careful to not remove any whitespace, just the **#** comment symbols.

Now let's launch the simulator as described in [Launching the Simulator](https://github.com/WPI-AIM/ambf/wiki/Launching-the-Simulator). Do you see the dVRK ECM, PSM, and MTM as shown below? If yes, great, otherwise close the simulator and double check to see if you have any unintended whitespaces or extra tab spaces in the [`ambf/ambf_models/descriptions/launch`](https://github.com/WPI-AIM/ambf/blob/master/ambf_models/descriptions/launch.yaml) file above. Correct these and relaunch the simulator

<p align="center">
<img src="https://github.com/WPI-AIM/ambf/wiki/Images/dVRK Arms AMBF Simulator.png" width="480">
</p>

### Controlling using RQT GUI
As a demo, some premade RQT files have been placed in [`ambf/ambf_utilities/rqt_perspectives`](https://github.com/WPI-AIM/ambf/tree/master/ambf_utilities/rqt_perspectives) to get you up and running. 

In a terminal, launch rqt_gui using:
```
rosrun rqt_gui rqt_gui
```

Now in the top menu of rqt_gui, navigate to `Perspectives` -> `Import`

From the file browser, head to [ambf/ambf_utilities/rqt_perspectives](https://github.com/WPI-AIM/ambf/tree/master/ambf_utilities/rqt_perspectives) and select the `ecm-psm-mtm-rqt-gui.perspective` file.
Note that AMBF could be installed in a non-default path in your system, so make sure to go to the correct path.

Great. You should see some topics already visible for selection in the rqt_gui. Select the checkbox for any topics to see the effect on the corresponding dVRK manipulator. Uncheck the checkbox to reset the commands. You 
can expand the topics in the RQT Gui to see what kind of command are we issuing to the manipulators.

### Controlling using the Python Client
Now let's get to the interesting part of finer control. Use the following python code snipet:

```python
# Import the Client from ambf_client package
from ambf_client import Client
import time

# Create a instance of the client
_client = Client()

# Connect the client which in turn creates callable objects from ROS topics
# and initiates a shared pool of threads for bi-directional communication 
_client.connect()

# You can print the names of objects found. We should see all the links found
# 
print(_client.get_obj_names())

# Lets get a handle to PSM and ECM, as we can see in the printed
# object names, 'ecm/baselink' and 'psm/baselink' should exist
ecm_handle = _client.get_obj_handle('ecm/baselink')
psm_handle = _client.get_obj_handle('psm/baselink')

# Similarly we can get a handle to any link lower in the hierarchy rather
# than the root link. Let's get a handle to MTMs wrist platform link
mtm_wrist_handle = _client.get_obj_handle('mtm/WristYaw')

# Let's sleep for a very brief moment to give the internal callbacks
# to sync up new data from the running simulator
time.sleep(0.2)

# Not we can print the pos and rotation of object
print('ECM Base Pos: ' ecm_handle.get_pos())
print('PSM Base Rotation as Quaternion: 'psm_handle.get_rot())
print('MTM Wrist Fixed Rotation: ', mtm_wrist_handle.get_rpy())

# We can get the number of children and joints connected to each object as
ecm_num_joints = ecm_handle.get_num_joints() # Get the number of joints of this object
psm_children_names = psm_handle.get_children_names() # Get a list of children names belonging to this obj

print('ECM has ', ecm_num_joints, ' Joints')
print('PSMs had following children ', psm_children_names)

Now let's control some joints
# The 1st joint, which the ECM Yaw
ecm_handle.set_joint_pos(0, 0)
# The 2nd joint, which is the ECM Pitch 
ecm_handle.set_joint_pos(1, -0.2)
# The 3rd Kinematic or 7th Actual Joint, which is the Prismatic Insertion Joint 
ecm_handle.set_joint_pos(6, 0.1)

# Lastly to cleanup
_client.clean_up()
```