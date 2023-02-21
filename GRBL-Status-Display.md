Welcome to the grbl-Status-light-tower-M5-Atom-Matrix wiki! I will write detailed instructions in the next few days. 
# Hardware
## Board
The board used is M5-Atom Matrix from M5Stack.
## Connection UART
The connection can be made with a grove cable.
### FluidNC Adaptation for additional UART
uart1:
  txd_pin: gpio.13
  rxd_pin: gpio.14
  baud: 115200
  mode: 8N1

uart_channel1:
  uart_num: 1

## Connection Light Tower
A circuit proposal will be forthcoming.

# Function
## Display
## Light Tower

# Status:
Idle
Run
Jog
Homing
Hold
Alarm
Door
Sleep



