

### Telemetry Mapping

The **HS-1 motion capture suit** streams real-time spatial orientation data over UART from an ESP32-C3 microcontroller using structured JSON frames at 50 Hz.

#### 1. Incoming UART Packet Schema (ESP32-C3 $\rightarrow$ Host)

```json
{
  "shoulder": {"p": 12.5, "y": 45.0, "r": -3.2},
  "forearm":  {"p": 8.1,  "y": 42.1, "r": -1.0},
  "hand":     {"p": 0.5,  "y": 40.0, "r": 0.0}
}

```

#### 2. Vector Mapping Transformation

`bno055_mapper.py` ingests the JSON payload and transforms the Euler angles (Pitch $p$, Yaw $y$, Roll $r$) into the input vector expected by the neural policy:

* **Degree Normalization:** Angles bounded within $[-180.0^\circ, 180.0^\circ]$ are scaled into $[-1.0, 1.0]$ via:

$$a_{\text{norm}} = \frac{a_{\text{deg}}}{180.0}$$


* **State Vector Allocation (`[1, 112]` Tensor):**
* `[0..2]`: Shoulder pitch, yaw, roll
* `[3..5]`: Forearm pitch, yaw, roll
* `[6..8]`: Hand pitch, yaw, roll
* `[9..111]`: Absorbed state slots (zero-padded or history buffer)