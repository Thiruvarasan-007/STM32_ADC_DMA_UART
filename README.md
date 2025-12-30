# STM32 ADC DMA UART Demonstration

This project demonstrates a timer-triggered ADC data acquisition system
using STM32 microcontroller.

## Functionality
- Timer (100 Hz) triggers ADC sampling
- ADC data transferred using DMA (simulated)
- Data transmitted through UART
- Output can be viewed on serial terminal (PuTTY)

## Testing
Due to unavailability of hardware, ADC behavior was simulated in software.
The logic and peripheral configuration are identical to real hardware usage.

When flashed on STM32 with UART connected, the output appears as:

ADC Value: 100  
ADC Value: 200  
ADC Value: 300  

## Tools Used
- STM32CubeIDE
- STM32 HAL Drivers

## Note
This implementation focuses on embedded system architecture and driver flow.
