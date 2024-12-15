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

You can check the action space definition here: [action_modes.py#L179](https://github.com/chernyadev/bigym/blob/6a3802e743fd71558b926e9903a23dfe1e9733b0/bigym/action_modes.py#L179).

> ⚠️ Floating base actions are applied in global space.

> ⚠️ Default set of DOFs is: X, Y, and RZ.

> ⚠️ Wrist joints do not exist on the real H1 robot, but were added them to allow more complex manipulation. Please refer to corresponding robot config [H1 config](https://github.com/chernyadev/bigym/blob/afefe40ad9c58920bb95606e782c1f6af0ed04f6/bigym/robots/configs/h1.py#L28).

## Floating Mode: **12 - 16 DOF**
- Floating base: **0 - 4**
  - X, Y, Z, RZ
- Arms: **10**
  - Left arm: **5**
  - Right arm: **5**
- Grippers: **2**
  - Left gripper: **1**
  - Right gripper: **1**

## Full-body Mode: **23 DOF**
- Legs: **10**
  - Left leg: **5**
  - Right leg: **5**
- Torso: **1**
- Arms: **10**
  - Left arm: **5**
  - Right arm: **5**
- Grippers: **2**
  - Left gripper: **1**
  - Right gripper: **1**

# Proprioception Observation Space

The order of values in proprioception states aligns with order of `self._joints` of the `Robot` instance and depends on action mode settings. Proprioception state contains positional values followed by corresponding velocities.

## Floating mode: **54 - 62 DOF**
- Proprioception: **52 - 60**
  - Positions: **26 - 30**
    - Arms: **8**
      - Left arm without wrist: **4**
      - Right arm without wrist: **4**
    - Left gripper joints: **8**
    - Left wrist: **1**
    - Right gripper joints: **8**
    - Left wrist: **1**
    - Floating Base: **0 - 4**
      - X, Y, Z, RZ
  - Velocities: **26 - 30**
    - Arms: **8**
      - Left arm without wrist: **4**
      - Right arm without wrist: **4**
    - Left gripper joints: **8**
    - Left wrist: **1**
    - Right gripper joints: **8**
    - Left wrist: **1**
    - Floating Base: **0 - 4**
      - X, Y, Z, RZ
- Proprioception Grippers: **2**
  - Left gripper state: **1**
  - Right gripper state: **1**

## Full-body mode: **76 DOF**
- Proprioception: **74**
  - Positions: **37**
    - Legs: **10**
      - Left leg: **5**
      - Right leg: **5**
    - Torso: **1**
    - Arms: **8**
      - Left arm without wrist: **4**
      - Right arm without wrist: **4**
    - Left gripper joints: **8**
    - Left wrist: **1**
    - Right gripper joints: **8**
    - Left wrist: **1**
  - Velocities: **37**
    - Legs: **10**
      - Left leg: **5**
      - Right leg: **5**
    - Torso: **1**
    - Arms: **8**
      - Left arm without wrist: **4**
      - Right arm without wrist: **4**
    - Left gripper joints: **8**
    - Left wrist: **1**
    - Right gripper joints: **8**
    - Left wrist: **1**
- Proprioception Grippers: **2**
  - Left gripper state: **1**
  - Right gripper state: **1**