The AMBF Description Format uses YAML to specify Bodies, Joints, Lights, Cameras and Sensors. The format
has been developed to make it easier for users to develop complex interconnected robots and mechanisms with fully customizable dynamic parameters while keeping the syntax easy and human readable. On one hand, this format has been inspired by **URDF** (Unified Robot Description Format) and **SDF** (Simulation Description Format) while on the other it's has been developed to address the key limitations and complexities of both URDF and SDF. The first and foremost goal of the format is the choice or markup language (YAML). In our experience, YAML is much easier to read and modify. 

# The Anatomy of the AMBF Format
In general, the current version 0.1 of the AMBF Format can specify the following objects
* **Rigid Bodies (Kinematic and Dynamic)**
  * Cartesian Controllers for these Bodies
* **Soft Bodies**
* **Joints**
  * Types of Joints
    * Prismatic or Slider Joints
    * Revolute, Hinge or Continous Joints
    * Point To Point or P2P Constraints
    * Fixed Joints
    * Linear Springs
    * Torsion or Angular Springs
  * Joint Controllers
* **Multiple Cameras as Viewports**
* **Lights**
* **Sensors**
  * Types of Sensors
    * Proximity Sensors (using Ray Tracking)
