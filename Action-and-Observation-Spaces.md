# Introduction

The action and proprioception observation spaces depend on the following settings of BiGym environment:

1. **Floating Base Setting**: Configurable for full-body control or upper-body control with a floating base.

   ```python
   ReachTarget(action_mode=JointPositionActionMode(floating_base=False))
   ReachTarget(action_mode=JointPositionActionMode(floating_base=True))
   ```

2. **Floating DOFs**: Optional list of DOFs when floating base is enabled. 

   ```python
   ReachTarget(action_mode=JointPositionActionMode(floating_dofs=[PelvisDof.X, PelvisDof.Y, PelvisDof.RZ]))
   ReachTarget(action_mode=JointPositionActionMode(floating_dofs=[PelvisDof.X, PelvisDof.Y, PelvisDof.Z, PelvisDof.RZ]))
   ```

3. **Robot Model**: This page focuses on the *H1 humanoid robot*, though several other robots are available.

   ```python
   ReachTarget(action_mode=JointPositionActionMode(robot_cls=H1))
   ReachTarget(action_mode=JointPositionActionMode(robot_cls=GoogleRobot))
   ```

# Action Space

Below is the action space mapping for the H1 humanoid robot. While the logic is similar, other robots have different action space mappings.

You can check the action space in the Mujoco viewer. The control space appears in the Control section on the right side of the viewer.

```python
env = ReachTarget(action_mode=JointPositionActionMode()

env.reset()

# Launch Mujoco viewer
env.mojo.launch_viewer()
```

<img src="https://github.com/user-attachments/assets/58be9ed1-13b9-4cfb-ae9a-a4737aa2e5d9" alt="Mujoco Viewer" width="400" />

## Floating Mode: **12 - 16 DOFs**
- Floating base: **0 - 4**
> Note: Floating base actions are applied in global space.

> Note: Default set of DOFs is: X, Y, and RZ.
  - X, Y, Z, RZ
- Hands: **8**
  - Left hand: **4**
  - Right hand: **4**
- Wrists: **2**
> Note: These joints do not exist on the real H1 robot, but were added to allow more complex manipulation. Please refer to corresponding robot config [H1 config](https://github.com/chernyadev/bigym/blob/afefe40ad9c58920bb95606e782c1f6af0ed04f6/bigym/robots/configs/h1.py#L28).
  - Left wrist: **1**
  - Right wrist: **1**
- Grippes: **2**
  - Left gripper: **1**
  - Right gripper: **1**

## Full-body Mode: **23 DOFs**
- Legs: **10**
  - Left leg: **5**
  - Right leg: **5**
- Torso: **1**
- Hands: **8**
  - Left hand: **4**
  - Right hand: **4**
- Wrists: **2**
  - Left wrist: **1**
  - Right wrist: **1**
- Grippes: **2**
  - Left gripper: **1**
  - Right gripper: **1**

# Proprioception Observation Space

The order of values in proprioception states aligns with the control space and depends on action mode settings. Proprioception contains positional values followed by velocities.

## Floating mode: *TBD*

## Full-body mode: *76*
- Proprioception: **74**
  - Positions: **37**
    - Legs: **10**
      - Left leg: **5**
      - Right leg: **5**
    - Torso: **1**
    - Hands: **8**
      - Left hand: **4**
      - Right hand: **4**
    - Left gripper joints: **8**
    - Left wrist: **1**
    - Right gripper joints: **8**
    - Left wrist: **1**
  - Velocities: **37**
- Proprioception Grippers: **2**
  - Left gripper state: **1**
  - Right gripper state: **1**