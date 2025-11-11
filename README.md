# Joystick Controlled Turtle (ROS 2 + Arduino)

This project implements a ROS 2 node that allows controlling the **Turtlesim** using an **Arduino joystick**. The Arduino reads analog values from the joystick, sends them via serial communication, and the ROS 2 node converts them into velocity commands (`geometry_msgs/msg/Twist`) for `/turtle1/cmd_vel`.

---

## Requirements

* Ubuntu 24.04
* ROS 2 Jazzy 
* Arduino UNO / Nano / Mega
* 2-axis joystick module
* Python 3.10+ with `pyserial`

---

## Wiring

| Joystick Pin | Arduino Pin   | Description               |
| ------------ | ------------- | ------------------------- |
| **+5V**      | 5V            | Power                     |
| **GND**      | GND           | Ground                    |
| **VRx**      | A0            | X-axis (turn)             |
| **VRy**      | A1            | Y-axis (forward/backward) |
| **SW**       | (optional) D2 | Push button               |

---

## Arduino Sketch

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  int x_val = analogRead(A0);
  int y_val = analogRead(A1);
  Serial.print(x_val);
  Serial.print(",");
  Serial.println(y_val);
  delay(50);
}
```

---

## ROS 2 Node Description

The `joystick_node.py` script performs the following tasks:

* Connects to the Arduino via serial port (`/dev/ttyACM0`).
* Reads joystick X and Y analog values continuously.
* Maps analog values (0–1023) to motion values (-1.0 to +1.0).
* Applies a small dead-zone to avoid unwanted drift.
* Publishes `Twist` messages to `/turtle1/cmd_vel` for Turtlesim.

---

## Running the Project

1. Build the ROS 2 workspace:

   ```bash
   cd ~/joy_ws/src
   git clone https://github.com/<yourusername>/joy_controller.git
   cd ~/joy_ws
   colcon build --symlink-install
   ```

2. Source and run the node:

   ```bash
   source install/setup.bash
   ros2 run joy_controller joystick_node
   ```

3. Launch Turtlesim separately (if needed):

   ```bash
   ros2 run turtlesim turtlesim_node
   ```

---

## Controls

| Joystick Motion | Turtle Action |
| --------------- | ------------- |
| Push Up         | Move forward  |
| Pull Down       | Move backward |
| Move Left       | Turn left     |
| Move Right      | Turn right    |
| Center          | Stop          |

---

## Troubleshooting

* **Always reads 1023** → Check GND and VRx/VRy wiring.
* **Turtle only rotates** → Swap X/Y axis mapping or check Arduino wiring.
* **Permission denied `/dev/ttyACM0`** →

  ```bash
  sudo usermod -a -G dialout $USER
  ```

  Then log out and log back in.

---

## Acknowledgment

This project was developed by following the tutorial ["ROS2 Arduino Joystick Control" By MechaMind Labs](https://youtu.be/QVdoAvO35Y4?si=HGJEqxxKSAzNzFOx), with modifications made for improved serial handling, dead-zone control, and parameter management.

---

## Author

Pragya Pandey

