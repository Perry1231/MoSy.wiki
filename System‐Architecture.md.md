The MoSy pipeline processes high-frequency sensor telemetry and computes motor actuation targets in three decoupled phases:

## Tensor Specifications

### Input Tensor (`observation`)
* **Shape:** `[1, 112]` (Float32)
* **Components:**
  - Torso z-coordinate & orientation quaternions ($w, x, y, z$).
  - Linear and angular velocity vectors ($v_x, v_y, v_z, \omega_x, \omega_y, \omega_z$).
  - 8-joint angular positions and velocities.
  - External force/contact vector states.

### Output Tensor (`action`)
* **Shape:** `[1, 8]` (Float32)
* **Range:** Normalized $[-1.0, 1.0]$
* **Mapping:** Directly controls joint actuators (2 degrees of freedom across 4 legs).