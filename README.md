# Robot Sensor System

A C++17 command-line simulation of a robot's sensors. It reads temperature, lidar and camera data, detects faults, and recalibrates the sensors that fail.

## What it shows

- **Polymorphism:** an abstract `Sensor` class with three sensor types, each with its own reading, calibration and display
- **Smart pointers:** sensors are held in `std::shared_ptr`, with no manual memory management
- **STL:** `unordered_map` for lookup by ID, `sort` and `for_each` with lambdas
- **Error handling:** exceptions and checks for invalid input

## Build and run

You need a C++17 compiler and CMake 3.10 or newer.

```bash
git clone https://github.com/Salma-adel35/robot-sensor-system-clean.git
cd robot-sensor-system-clean
cmake -S . -B build
cmake --build build
./build/robot_sensor_system
```

Run it from the project root. The program saves its logs and reports in `data/`, and it cannot find that folder from inside `build/`.

## Menu

The program starts with three sensors: an engine temperature sensor, a front lidar and a side camera.

| Option | Action |
| --- | --- |
| 1 | Add a sensor (10% chance that it starts with a fault) |
| 2 | Remove a sensor by ID |
| 3 | Read all sensors (every third read also runs diagnostics) |
| 4 | Display all sensors |
| 5 | Run diagnostics, recalibrate faulty sensors and save a report |
| 6 | Save readings to `data/logs.txt` |
| 7 | Show the contents of `data/config.txt` |
| 8 | Sort sensors by reading |
| 9 | Turn a simulated fault on or off by ID |
| 10 | Exit |

## Project layout

```text
├── include/   Class declarations
├── src/       Implementations and the menu (main.cpp)
└── data/      Configuration, logs and diagnostics reports
```

## Team

- [Salma Adel](https://github.com/Salma-adel35): core development, diagnostics, menu and integration
- Rowan Ali: sensor implementation
- Mohamed Fouad: sensor manager
