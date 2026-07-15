Example showing usage of a contact sensor

Create a new ADF file or add this definition to an existing ADF file

```yaml
bodies: [BODY Box]
sensors: [SENSOR Contact]
high resolution path: ./high_res/
low resolution path: ./low_res/
namespace: /ambf/env/
ignore inter-collision: false
BODY Box:
  name: box
  namespace: bodies/
  shape: BOX
  geometry: {x: 1.0, y: 1.0, z: 1.0}
  collision shape: BOX
  collision geometry: {x: 1.0, y: 1.0, z: 1.0}
  mass: 1.0
  collision margin: 0.001
  scale: 1.0
  friction:
    rolling: 0.0
    static: 0.5
  restitution: 0.1
  damping:
    angular: 0.5
    linear: 0.6
  location:
    position:
      x: 0.0
      y: 0.0
      z: 0.0
    orientation:
      r: 0.0
      p: 0.0
      y: 0.0
  color components:
    ambient:
      level: 1.0
    diffuse:
      b: 0.8
      g: 0.36563
      r: 0.0
    specular:
      b: 0.0
      g: 0.0
      r: 0.0
    transparency: 1.0
  collision groups: []
  passive: false

SENSOR Contact:
  name: contact_sensor
  namespace: sensors/
  parent: BODY Box # Parent to any existing body in the scene for which to report contact with
  type: CONTACT # Define the sensor type
  distance threshold: 0.1 # Distance at which to activate the response (needs to be within broadphase overlap)
  process contact details: true # Report extensive event data associated with each contact
  visible: true # Flag to enable visualizing of contact points
  visible size: 0.001 # Size of points if visible
```
Save the above snippet as `contact_sensor_example.yaml`.

Then run as

```bash
ambf_simulator -a contact_sensor.yaml
```

You should see a box (and the contact sensors are attached to it). They can be queried either via ROS topics (`ros2 topic echo /ambf/env/sensors/contact/State`), or via AMBF Python Client (`client.get_obj_handle('contact')`). See [ContactSensor](https://github.com/WPI-AIM/ambf/blob/ambf-3.0/ros_modules/ambf_client/python/ambf_client/ambf_sensor.py#L150) class implementation for API details.


