# SPI: accelerometer data-ready interrupt

Configures an SPI accelerometer, then reads its X-axis high byte each time the sensor signals new data on an
interrupt pin. The register values are those of the ST LIS3DSH, the accelerometer that the STM32F407G-DISC1
board wires to these same pins.

| | |
|---|---|
| MCU | STM32F429ZI (CubeMX board STM32F429I-DISC1), 180 MHz |
| SPI | SPI1 master, mode 0, prescaler 2 (45 Mbit/s from the 90 MHz APB2 clock) |
| Pins | PA5 SCK, PA6 MISO, PA7 MOSI, PE3 chip select (GPIO, idle high), PE0 data-ready interrupt (EXTI0) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

At start-up, two register writes, each framed by pulling PE3 low:

| Register | Value | Meaning on the LIS3DSH |
|---|---|---|
| 0x20 CTRL_REG4 | 0x91 | 1600 Hz output data rate, X axis on |
| 0x23 CTRL_REG3 | 0xC8 | data-ready signal on INT1, active high |

On each rising edge on PE0, `HAL_GPIO_EXTI_Callback()` sends `0x29 | 0x80` (read OUT_X_H) and receives one byte
into `spi_rx_buf[0]`.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect the accelerometer to the pins above, build, debug, and watch `spi_rx_buf` change as you tilt it.

The LIS3DSH datasheet allows an SPI clock of at most 10 MHz. If the readings look wrong, raise the SPI1
prescaler in CubeMX to 16 (5.6 Mbit/s) and regenerate the code.
