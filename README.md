# STM32 IMU and OLED — Digital Filtering and 3D Visualization

An embedded C/C++ prototype that reads an MPU6050 six-axis inertial sensor, filters its signals and visualizes sensor-driven motion as a wireframe cube on an SSD1306 OLED display.

## Hardware and software

| Component | Role |
| --- | --- |
| STM32F401 (ARM Cortex-M4) | Embedded processing |
| MPU6050 | Three-axis accelerometer and gyroscope |
| SSD1306 OLED | Sensor data and wireframe visualization |
| I2C2 | IMU interface |
| I2C1 | OLED interface |
| FreeRTOS / CMSIS-RTOS2 | Application task scheduling |
| STM32CubeIDE / CubeMX | Firmware and peripheral configuration |
| U8g2 | Display graphics library |

## Signal processing architecture

```text
MPU6050 → I2C2 → Raw sensor samples
                         │
                  Scaling / conversion
                         │
              Per-axis IIR biquad filters
                         │
              Sensor-driven 3D rotation
                         │
                 Perspective projection
                         │
                SSD1306 OLED (I2C1)
```

The IMU driver scales raw acceleration and angular-rate samples and optionally applies a low-pass biquad independently to all six channels. The display task uses filtered acceleration components to drive a wireframe cube; this is a visualization experiment, not a validated attitude estimator.

## DSP implementation

The existing filter module provides a second-order Butterworth low-pass biquad with quality factor Q = 1/√2, using the normalized transfer function:

```text
         b0 + b1 z^-1 + b2 z^-2
H(z) = ------------------------
          1 + a1 z^-1 + a2 z^-2
```

The active sample-processing routine uses a transposed direct-form II structure:

```text
y[n] = b0 x[n] + s1
s1   = b1 x[n] - a1 y[n] + s2
s2   = b2 x[n] - a2 y[n]
```

See [biquad_filter.c](Bsp/imu/filters/biquad_filter.c) for the existing implementation and [MPU6050.cpp](Bsp/imu/MPU6050.cpp) for its integration with the sensor. These descriptions refer to code present in the repository; authorship of bundled filter and driver code is not asserted.

## Repository layout

| Path | Contents |
| --- | --- |
| [UserApp/main.cpp](UserApp/main.cpp) | Sensor and OLED task, rotation and projection |
| [Bsp/imu/](Bsp/imu/) | IMU driver and filters |
| [3rdParty/u8g2/](3rdParty/u8g2/) | Graphics library |
| [Core/](Core/) | MCU initialization |
| [OLED.ioc](OLED.ioc) | CubeMX configuration |

## Build and reproduction

Open the existing project in STM32CubeIDE, inspect the I2C pin assignments and clock settings in `OLED.ioc`, and build and flash the firmware onto compatible hardware. Connect the MPU6050 and OLED to the configured buses.

The documentation revision was not compiled or tested on hardware.

## Validation roadmap

- Measure the effective sensor sampling interval and enforce a periodic acquisition schedule.
- Verify filter initialization units: the coefficient formula uses a factor of 10^-6, consistent with a sample period in microseconds, while the caller names its argument as an update rate. Confirm the intended cutoff frequencies against a MATLAB or SciPy reference.
- Compare unfiltered and filtered sensor data, frequency response and noise statistics.
- Replace direct acceleration-to-angle mapping with a physically meaningful tilt estimate or sensor fusion algorithm.
- Measure display refresh rate and CPU utilization.

This project provides a useful starting point for investigating embedded DSP. No measured filter response, sampling rate or attitude accuracy is claimed.
