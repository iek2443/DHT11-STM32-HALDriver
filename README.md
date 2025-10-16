# DHT11-STM32-HALDriver

A driver for the DHT11 temperature and humidity sensor using the STM32 HAL GPIO and Timer interface.

---


## Features

- Reads **temperature** and **humidity** data from the DHT11 sensor  
- Uses **GPIO** for communication and a **hardware timer** for microsecond delays  
- Compatible with all **STM32 MCUs** using the **HAL library**  
- Simple integration into **STM32CubeIDE** projects  
- Clean, readable, and well-documented source code  

---


## Files

- `dh11t.c` – Source file containing all driver logic.
- `dht11.h` – Header file with enums, structs, and function declarations.
---

## Data Structure

```c
typedef struct
{
    uint16_t Humidity;                   // Relative humidity value (%)
    uint16_t Temperature;                // Temperature value (°C)
    DHT11_Measurement_t Measurement;     // Status: DHT11_SUCCESS or DHT11_FAILD
} DHT11_t;
 ```
### Description
| Field | Type | Description |
|-------|------|-------------|
| `Humidity` | `uint16_t` | Measured relative humidity value in percentage (%) |
| `Temperature` | `uint16_t` | Measured temperature value in degrees Celsius (°C) |
| `Measurement` | `DHT11_Measurement_t` | Indicates whether the measurement succeeded or failed |

This structure is automatically filled when calling the `Measure_DHT11()` function.

---

## Configuration


1) **Configure the timer for 1 µs resolution.**  
   The DHT11 sensor requires precise microsecond timing.  
   Configure your timer (for example, **TIM6**) to run at **1 MHz (1 µs per tick)**.  
   This is necessary for the `DHT11_Delay_us()` function to work correctly.


2) **Include the correct HAL driver in `dht11.h`.**  
   Add the proper HAL header file for your MCU family:
   ```c
   #include "stm32f4xx_hal.h"       // Use the HAL include for your specific MCU
   ```

   
3) **Set up the pin and timer definitions.**
   Adjust the following definitions according to your hardware:
   ```c
   #define DHT11_Pin                 GPIO_PIN_1
   #define DHT11_GPIO_Port           GPIOA
   #define TIM_DHT11                 TIM6
   ```

4) **Modify pin state macros if needed.**
   You can adjust these values according to your logic levels or GPIO handling:
   ```c
   #define DHT11_Pin_Reset          0
   #define DHT11_Pin_Set            1
   #define DHT11_Pin_Read_Reset     0
   #define DHT11_Pin_Read_Set       1      
   ```


5) **Start the timer before taking measurements.**
   Start the timer before calling the Measure_DHT11() function:
   ```c
   HAL_TIM_Base_Start(&htim6);    
   ```
   This should be done only once — you don’t need to start the timer repeatedly.


## Usage Example
```c
#include "dht11.h"

DHT11_t DHT11;

int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_TIM6_Init();

    HAL_TIM_Base_Start(&htim6);  // Start the timer once

    while (1)
    {
        Measure_DHT11(&DHT11);
        HAL_Delay(1100);  // The DHT11 should be read no more than once per second
    }
}
```

---
## Contributing

Feel free to contribute with issues or pull requests.

---
## License

This driver is provided **as-is**, without any warranty of any kind.  
You are free to **use, modify, and integrate** it into your own projects.  
Please give proper credit if you include it in public or open-source repositories.

---
## Author

Created by **iek2443**  
October 16, 2025

---


      
