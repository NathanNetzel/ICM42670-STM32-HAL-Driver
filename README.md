# ICM42670 STM32 HAL Driver

C driver library for the ICM42670 6-axis IMU sensor (3-axis accelerometer + 3-axis gyroscope).  
Designed for STM32 microcontrollers using the STM32 HAL library and SPI interface.

---

## **Features**

- Verify device ID (`WHO_AM_I`)  
- Configure accelerometer output data rate, range, and mode  
- Configure gyroscope output data rate, range, and mode  
- Enable data-ready interrupts on INT1  
- Read X, Y, Z accelerometer data  
- Read X, Y, Z gyroscope data  
- Read internal temperature  
- SPI communication with manual chip select control  
- Basic error handling  

---

## **Requirements**

- STM32 MCU with STM32 HAL library  
- SPI hardware interface connected to ICM42670 sensor  
- Basic experience with embedded C and STM32CubeIDE or similar  

---

**Note:**  
This driver includes `#include "stm32f4xx_hal.h"` in the header files and is configured for STM32F4 series.  
Adjust HAL include and hardware-specific settings if using another STM32 family.

## **Quick Start**

1. Add driver files to your project

Include `ICM42670.c` and `ICM42670.h` in your STM32 project source folder.

2. Configure your hardware

Set up SPI peripheral and GPIO pins for SPI and Chip Select (CS) according to your board schematic.

3. Initialize driver handle structure

```c
ICM42670_HW_InitTypeDef ICM42670_Handle = {
    .SPIhandler = &hspi1,             // Your SPI handle configured in your project
    .CS_GPIOport = GPIOA,             // GPIO port of CS pin
    .CS_GPIOpin = GPIO_PIN_4,         // GPIO pin of CS
    .SPI_Timeout = 100                // SPI timeout in milliseconds
};
```

4. Verify sensor connection

```c
if (ICM42670_ID_Verify(&ICM42670_Handle) != ICM_NO_ERROR) {
    // Handle error: sensor not detected
}
```

5. Configure accelerometer and gyroscope

```c
ICM42670_Set_Accelerometer(&ICM42670_Handle, ICM_A_ODR_1600, ICM_A_RANGE_16, ICM_A_LOW_NOISE_MODE);
ICM42670_Set_Gyrometer(&ICM42670_Handle, ICM_G_ODR_1600, ICM_G_RANGE_2000, ICM_G_LOW_NOISE_MODE);
```

6. Enable data-ready interrupt

```c
ICM42670_Set_Interrupt_Measurement(&ICM42670_Handle);
```

7. Read sensor data

```c
ICM42670_Data_TypeDef accel_data;
ICM42670_Data_TypeDef gyro_data;
ICM42670_Temp_Data_TypeDef temp_data;

ICM42670_A_Data_Read(&ICM42670_Handle, &accel_data);
ICM42670_G_Data_Read(&ICM42670_Handle, &gyro_data);
ICM42670_T_Data_Read(&ICM42670_Handle, &temp_data);

// Process accelerometer, gyroscope, and temperature data
```

---

## **API Overview**

- `ICM42670_ID_Verify()` — Verify sensor presence  
- `ICM42670_Set_Accelerometer()` — Set accelerometer ODR, range, and mode  
- `ICM42670_Set_Gyrometer()` — Set gyroscope ODR, range, and mode  
- `ICM42670_Set_Interrupt_Measurement()` — Configure data-ready interrupt  
- `ICM42670_A_Data_Read()` — Read accelerometer X, Y, Z  
- `ICM42670_G_Data_Read()` — Read gyroscope X, Y, Z  
- `ICM42670_T_Data_Read()` — Read internal temperature  
- `ICM42670_SingleRegister_Read()` / `ICM42670_SingleRegister_Write()` — Low-level register access  

---

## **License**

This project is licensed under the MIT License. See the LICENSE file for details.

---

## **Author**

Nathan Netzel  
Electrical Engineering Student - Londrina State University

