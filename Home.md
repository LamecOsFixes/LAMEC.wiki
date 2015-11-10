# Ligação  **USART2 <-> F4**
**F4 <-> USART**    
 GND   <->   GND     
 PA2-TX   <->   RX    
 PA3-RX   <->   TX

# **Tramas Utilizadas**
Tramas utilizadas no projecto
### AT COMMAND (0x08)

0x08 | FrameID (0x00) | AT Command (1byte) | Parameter Value (nbytes - optional)

### AT RESPONSE

0x88 | FrameID (1byte) | AT Command (1byte) | Status (1byte) |  Parameter Value (nbytes - optional)

### ZigBee Transmit Request

0x10 | FrameID (1byte) | Dest. Address 64bits (8bytes) | Dest. Address 16bits (2bytes) | Broadcast Radius

 