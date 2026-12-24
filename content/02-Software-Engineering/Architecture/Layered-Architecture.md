---
title: Layered Architecture
---
### Overview
The layered architecture is a pattern to achieve independence and separation. This is a nice pattern for embedded systems, especially when it is possible that the MCU the software is being programmed on is different from the production MCU. 

```mermaid
flowchart TD
	A[Application] --> B[Service]
	B --> C[HAL]
	C --> D[MCU HAL]
	D --> E[MCU]
	A --> F[OS]
	A --> G[Utils]	
```

The diagram above shows a variant of the layered architecture that I learned. In a nutshell, from hardware to application layer, each layer adds another level abstraction, while making sure that on calls from top levels to lower levels are allowed and never the other way around.

An example for MCUs would be that we have an STM32 Nucleo F401RE, which has a specific way to adress registers in order to toggle a LED for instance (`our hardware/MCU`). For STM32 we have a vendor provided HAL that is not bad for basic things (`MCU HAL`), giving us functions like `HAL_GPIO_TogglePin`. In many cases we would want our own HAL, which might use the vendor HAL, or we implement our own register read/writes (`HAL`). On top of that we slowly reach more abstract levels, where we do not care which MCU is underneath, as in these higher layers we simply call things from HAL and implement our own logic around it, for example an emergency mode LED, where the LED is constantly blinking. This on the other hand is being called in our `Application` as `emergencyModeLED` for example in case we run into some emergency condition. 

`OS` and `Utils` are pretty much another service layer, but we can still have them more granular, to implement timers, schedulers, filters, etc. 

### Worth it?
Depends on the use case for sure. With something like my [Flight Computer](05-Projects/STM32-Mission-Computer) it is almost a must, since for each added sensor and logic for the sensor the complexity grows without any abstraction. Initial planning and isolation needed to realise each layer gives more initial work but facilitates a lot of things when the project grows. 

For other maybe much smaller scale embedded applications, a classic monolithic architecture works much better. 