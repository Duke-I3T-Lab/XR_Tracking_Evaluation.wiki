# Server-Side Data Collection Procedure

This document summarizes the server-side operations for managing synchronization, data collection, and data transfer involving XR devices and sensor data collection devices.

## Code Files Involved
- `server.py`
- `FTP_server.py`
- `websocket_server.py`
- `ViconLogger.py`
- `listener_time.py`

---

## Overview

The server manages synchronization of timestamps, controls data collection commands, logs ground-truth trajectories, and handles data uploads via FTP and WebSocket protocols.

---

## 1. Time Synchronization and Command Control (`server.py`, `listener_time.py`)

- The server runs a UDP socket on port 6666 to listen for connection and synchronization requests from devices.
- `listener_time.py` subscribes to ROS topic `/vicon/wand/wand` to receive ground-truth pose timestamps, which are made available to the server process.
- The server launches a subprocess running the ROS listener (`listener_time.py`) and continuously updates a shared global timestamp variable in a thread-safe manner.
- For each connected device, a dedicated thread repeatedly sends the current ROS timestamp via UDP every 100 ms for about 8 seconds to synchronize device clocks.
- Upon completion, devices are marked as "synced".
- The server accepts console commands:
  - `begin`: starts data collection on all synced devices by sending UDP start commands.
  - `end`: stops data collection by sending UDP stop commands.
  - `exit`: shuts down the server.
- Sync and collection start/stop timestamps are recorded in local files for later analysis.

---

## 2. Ground-Truth Pose Logging (`ViconLogger.py`)

- Subscribes to multiple Vicon topics for labeled objects/devices, collecting 6DOF pose data in real-time.
- Logs timestamped translation and rotation data into separate CSV files per object.
- Starts/stops logging based on UDP messages `"Start Collection:"` (with object list) and `"End Collection"`.
- Runs a UDP listener on port 10000 that waits for collection control messages from the sync server or other orchestrators.
- Handles graceful shutdown on interrupt signals.

---

## 3. Data Transfer and Storage

### FTP Server (`FTP_server.py`)

- Implements a lightweight FTP server exposing a directory for XR devices (except Apple Vision Pro) to upload or download files.
- Uses `pyftpdlib` with a dummy authorizer allowing full permissions (`elradfmw`) within a defined directory (Need to run with "Sudo").
- Listens on the default FTP port 21.

### WebSocket Server (`websocket_server.py`)

- Runs an asyncio-based WebSocket server to receive estimated pose from Apple Vision Pro (as Swift does not support FTP).
- Saves incoming data chunks into timestamped CSV files under a specific directory (`device_trajectory_logs`).


***

# Sensor Data Collection Device Procedure

This procedure describes the operation of the sensor data collection device (on the single board computer), responsible for capturing IMU and infrared camera data and communicating with the server for coordinated data collection.

---

## Initialization

1. **Setup Data Directories:**
   - Create the following directories if not existing: `data/cam0`, `data/cam1`, and `data/imu`.
   
2. **Configure UDP Communication:**
   - Create a non-blocking UDP socket bound to port 11111 for receiving control messages from the server.
   
3. **Initialize RealSense Sensor Pipeline:**
   - Disable all streams initially.
   - Enable the following streams with specified settings:
     - Gyroscope stream at 200 Hz.
     - Accelerometer stream at 200 Hz.
     - Infrared camera streams (two cameras) at 30 FPS, resolution 640x480, Y8 format.
   - Configure sensor options (e.g., auto-exposure for infrared camera, disable emitter and motion correction).
   - Wait for 3 seconds to allow sensor initialization.
   
4. **Send Presence Notification:**
   - Send a UDP message to the server with the device identifier (e.g., `"SensorCollector:<local_ip>"`) to register availability.

---

## Data Collection Loop

1. **Wait for Server Commands:**
   - Listen for UDP messages on the socket.
   - Supported commands:
     - `"Start Collection"`: Begin recording IMU and infrared camera data.
     - `"End Collection"`: Stop recording and prepare to shut down.
   
2. **Data Handling While Collecting:**
   - For each incoming frame from the RealSense sensors:
     - If the frame is from Infrared Camera 1 or 2, save the frame as a PNG image in the respective directory:
       - `data/cam0/` for camera 1.
       - `data/cam1/` for camera 2.
     - Log the timestamp and saved filename to corresponding CSV files (`cam0.csv`, `cam1.csv`).
     - If the frame is IMU data (gyro or accelerometer):
       - Cache the latest gyro and accelerometer readings.
       - When both are updated, write their combined timestamped data to `data/imu/data.csv`.
   
3. **Stop and Cleanup:**
   - Upon receiving `"End Collection"`, stop the RealSense pipeline and close all open files.
   - Rename the `data/` folder with a timestamp suffix (e.g., `data_YYYYMMDD_HHMMSS`) for archiving.
   - Exit the application.

---

## Communication

- The device communicates with the server exclusively via UDP on port 11111.
- It sends status updates and responds to control commands ensuring synchronized collection across devices.



***

# XR Device Data Collection Procedure

This procedure outlines the operation of the XR device (using the Magic Leap 2 as an example) for capturing, synchronizing, and uploading head tracking pose data during a data collection session.

---

## Initialization

1. **Input Actions Setup:**
   - Initialize input actions to capture the device's head position (`/devicePosition`) and head rotation (`/deviceRotation`).
   - Enable these input actions to start reading pose data.

2. **CSV File Preparation:**
   - Create a CSV log file (e.g., `HeadTrackingData.csv`) in the device's persistent storage.
   - Write the CSV header including fields for timestamp, position (x, y, z), and quaternion rotation (4 values).

3. **UDP Synchronization:**
   - Start a background UDP listener thread to receive periodic ROS-based timestamp messages from the server.
   - Continuously send the device's IP address to the server until the first timestamp is received, allowing the server to identify and synchronize the device.

---

## Data Collection During Runtime

1. **Synchronize Timestamps:**
   - Upon receiving timestamps from the server, compute an average offset between the server (ROS) time and local device time.
   - Use this offset to adjust all locally captured timestamps for accurate temporal alignment.

2. **Capture Pose Data:**
   - On every frame update, read the current head position and rotation data from the input actions.
   - Before timestamp offset calculation:
     - Buffer pose data locally in a queue.
   - After timestamp offset computation:
     - Adjust the local timestamps using the offset.
     - Move buffered data and current data into a synchronized data queue.

3. **Batch Data Writing:**
   - Asynchronously write pose data in batches (e.g., 50 entries) to the CSV file at a regular interval (e.g., every 100 ms).
   - This batch processing improves performance and reduces file I/O overhead.

---

## Completion and Upload

1. **Stop Condition Handling:**
   - Monitor a quit flag which can be triggered by receiving a "Stop Collection" UDP message or by a specific user input (e.g., trigger button press).
   - On quit, stop collecting and stop further writing to the file.

2. **Final Data Flush and Cleanup:**
   - Perform a final flush of buffered data to the CSV file before closing the file stream.
   - Clean up input actions and related resources.

3. **Upload Data File:**
   - Upload the completed CSV file to a configured FTP server using asynchronous FTP protocols.
   - Use credentials stored in shared variables.
   - After successful upload, quit the application automatically.

---

## Network Communication Summary

- The device communicates with the server via UDP for timestamp synchronization and control commands.
- IP address and device identifier are sent periodically for device registration until synchronization is established.
- The timestamp offset calculation ensures time alignment with the server's ROS clock for accurate data fusion.

