# MoSy — System & File Behavioral Specification

```text
               +-------------------------------------------+
               |                main.py                    |
               |          (50 Hz Control Loop)             |
               +--------------------+----------------------+
                                    |
     +------------------------------+------------------------------+
     |                              |                              |
     v                              v                              v
[telemetry]                     [ai_core]                     [kinematics]
 ├── serial_reader.py            └── onnx_engine.py            ├── servo_mapper.py
 └── bno055_mapper.py                                          └── pca9685_driver.py

```

---

## 1. Core Dispatcher (`main.py`)

* **Role:** Orchestrates the system pipeline and enforces a strict **20 ms (50 Hz)** control cycle.
* **Nominal Execution Behavior:**
1. Captures high-precision frame start time via `time.perf_counter()`.
2. Sequentially polls telemetry ingestion, AI policy inference, and kinematic mapping.
3. Computes active processing time $\Delta t$. If $\Delta t < 20\text{ ms}$, suspends thread execution for `time.sleep(0.020 - \Delta t)` to maintain 50 Hz cycle timing.


* **Exception & Termination Handling:**
* Catches `KeyboardInterrupt` (Ctrl+C), safely closes the open UART serial handle via `serial_reader.close()`, and exits without leaving orphan threads or locked serial ports.



---

## 2. Telemetry Ingestion Pipeline (`src/telemetry/`)

### `serial_reader.py` (UART Serial Ingestion)

* **Connected Hardware Behavior:**
* Opens a `pyserial` interface with the **HS-1 suit** ESP32-C3 microcontroller at `115200` baud.
* Operates in **non-blocking mode**: flushes stale input buffers continuously, extracting only the latest JSON frame to eliminate latency accumulation.


* **Disconnected / Dry-Run Fallback:**
* If the specified COM / `/dev/ttyUSB` port is missing or busy, logs a warning and returns `None`/`False` without crashing, enabling instant simulation mode.



### `bno055_mapper.py` (Sensor Normalization)

* **Nominal Processing Behavior:**
* Receives raw HS-1 JSON packets formatted as:
`{"shoulder":{"p":..., "y":..., "r":...}, "forearm":..., "hand":...}`
* Normalizes Euler angles from degrees to $[-1.0, 1.0]$ by dividing by $180.0$.
* Populates the primary slots of a 112-dimensional `np.ndarray(shape=(1, 112), dtype=np.float32)` state vector required by the ONNX policy.


* **Corrupted Packet Resilience:**
* If an arm segment is missing or unreadable, defaults affected joint slots to `0.0` to preserve vector shape without throwing runtime exceptions.



---

## 3. AI Inference Core (`src/ai_core/onnx_engine.py`)

* **Role:** Evaluates normalized state vectors and outputs target motor actions.
* **Execution Profile:**
* Loads `models/mosy_policy.onnx` into memory via `onnxruntime.InferenceSession`.
* Ingests state inputs of shape `[1, 112]` and outputs an 8-joint action array `[1, 8]` bounded within $[-1.0, 1.0]$.
* Total compute duration remains under **$< 0.1\text{ ms}$** on standard host CPUs.



---

## 4. Kinematics & Actuation (`src/kinematics/`)

### `servo_mapper.py` (Action Translator)

* **Execution Profile:**
1. Parses joint bounds, direction flags, and offsets from `config/joints.json` on initialization.
2. Accepts target actions $[-1.0, 1.0]$ from the AI engine.
3. For each of the 8 robot joints:
* Scales action values to angular displacement (e.g., $\pm 45^\circ$).
* Applies direction reversal if `"inverted": true` is flagged in configuration.
* Applies joint calibration zero-point `"offset_deg"` (e.g., $90^\circ$).
* Maps computed angles to microsecond PWM pulse durations ($500\,\mu\text{s} \dots 2500\,\mu\text{s}$).





### `pca9685_driver.py` (I2C Servo Controller)

* **Hardware Mode Behavior:**
* Connects to the PCA9685 controller over I2C at address `0x40`.
* Converts pulse durations into 12-bit PWM register values ($0 \dots 4095$) and commits output across target channels.


* **Dry-Run Mode Behavior:**
* If no physical I2C bus is detected (e.g., running on a host laptop without I2C hardware), catches the initialization fault, emits a dry-run warning, and bypasses physical bus writes while allowing the 50 Hz execution loop to continue benchmarking.



---

## 5. Resources & Configurations (`config/` & `models/`)

* **`config/joints.json`:** External configuration declaring joint calibration offsets, pulse width bounds, and inversion flags. Reloads on startup without code modification.
* **`models/mosy_policy.onnx`:** Pre-compiled PPO reinforcement learning policy ($< 1\text{ MB}$) for low-footprint execution across any hardware host.