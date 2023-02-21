Welcome to the grbl-Status-light-tower-M5-Atom-Matrix wiki! I will write detailed instructions in the next few days. 
# general description

# configuration of the pins
grbl_hub_local_config.h  
struct grbl_hub_pin_config_t {                                
  int8_t pin_RXD_Uart_to_cnc = 26;                            Controller  TX or GPIO 13 = TXD
  int8_t pin_TXD_Uart_to_cnc = 32;                            // TXD grove gelb      --> M5 Stack Atom  = 32 --> connnected to Bart Dring 6er CNC Controller  RX or GPIO 14 = RXD
  int8_t pin_Spindle_ON_Info_Output = 0;                      // GPIO Pin Info Spindel ON
  int8_t pin_MIST_ON_Info_Output = 0;                         
  int8_t pin_FLOOD_ON_Info_Output = 0;                        
  int8_t pin_Light_Tower_red = 19;  
  int8_t pin_Light_Tower_orange = 23;  
  int8_t pin_Light_Tower_green = 33;  
 } grbl_hub_config ;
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



