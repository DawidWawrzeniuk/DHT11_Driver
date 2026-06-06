# DHT11 Driver - STM32

A lightweight **DHT11** temperature and humidity sensor driver implemented for STM32 microcontrollers using the HAL (Hardware Abstraction Layer) library in STM32CubeIDE.

The application reads data from the sensor using a software-implemented 1-wire protocol and transmits the measured values over the serial port (UART) for real-time monitoring in a serial terminal.

---

## 🛠 Hardware Configuration & Peripherals

The project utilizes the following MCU peripherals:

* **USART2**: Configured for serial communication with the PC. 
  * **Baud Rate**: `38400`
  * **Word Length**: `8 Bits`
  * **Stop Bits**: `1`
  * **Parity**: `None`
* **TIM6**: A basic timer configured as a microsecond ($1\,\mu\text{s}$) time-base. The prescaler is adjusted to clock the timer at 1 MHz, providing the precise microsecond delays required by the DHT11 protocol.
* **GPIO (PA1)**: Dedicated data line for the DHT11 sensor. The pin dynamically switches its mode between Output (Open-Drain with internal pull-up) and Input during communication.

---

## 🔌 Connection Diagram

| DHT11 Sensor Pin | STM32 Board Pin (e.g., Nucleo) | Notes |
| :--- | :--- | :--- |
| **VCC** | 3.3V or 5V | Sensor power supply |
| **GND** | GND | Ground |
| **DATA** | **PA1** | Data line (requires a ~4.7kΩ pull-up resistor to VCC if your sensor module lacks one) |

---

## 🚀 Key Functions in Code

1. **`__io_putchar(int ch)`**: Retargets the standard C library `printf()` function to output via `USART2`. It also automatically appends a carriage return (`\r`) whenever a newline (`\n`) character is detected.
2. **`delay(uint16_t time)`**: Implements a blocking delay in microseconds ($1\,\mu\text{s}$) using the hardware counter `TIM6`.
3. **`DHT11_Start()` & `DHT11_Check_Response()`**: Handles the initial handshake by pulling the data line low for 18 ms, releasing it, and then verifying the presence pulse response from the DHT11.
4. **`DHT11_Read()`**: Reads a single byte (8 bits) of data from the sensor by measuring the duration of the high-level pulse sent by the DHT11.

---

## 📊 Output Format (Serial Terminal)

Data is outputted to the serial console approximately every 1 second. Example output in a terminal emulator (e.g., PuTTY, Tera Term, RealTerm):

```text
TEMP:- 23.00
RH:- 45.00 
TEMP:- 23.00
RH:- 46.00
