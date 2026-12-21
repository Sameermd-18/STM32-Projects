# STM32 embedded projects

These projects use the STM32F103RB and STM32 HAL. Each project folder has its own firmware and documentation.

| Project | What it does | Main techniques |
| --- | --- | --- |
| [DC motor health monitor](Motor_Health/) | Sends speed, current, voltage, casing temperature and fault flags to an ESP32 | FreeRTOS queues, CAN, ADC, PWM, I²C and encoder feedback |
| [Bluetooth-controlled car](Modular_car/) | Drives two motor pairs from Bluetooth serial commands | Interrupt-driven UART, TIM3 PWM and GPIO |
| [MPU6050 and LCD](01_I2C_MPU6050/) | Reads motion and temperature data and displays X-axis acceleration | Shared I²C bus, burst reads and signed data conversion |

## Where to start

- **Motor monitoring** — compare the [STM32 task and CAN implementation](Motor_Health/Core/Src/main.c) with the [ESP32 receiver](Motor_Health/ESP32_Receiver/main/main.c). The project README includes bench readings and warning thresholds.
- **Vehicle control** — check the [command table](Modular_car/README.md#current-bluetooth-commands) before testing. The current command letters differ from conventional direction initials.
- **Sensor interfacing** — follow the [14-byte sensor read](01_I2C_MPU6050/Core/Src/main.c) from raw register values to the LCD.
