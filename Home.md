# Ligação  **USART2 <-> F4**
**F4 <-> USART2**    
 GND   <->   GND     
 PA2-TX   <->   RX    
 PA3-RX   <->   TX

# **Tramas Utilizadas**
Tramas utilizadas no projecto
### AT COMMAND (0x08)

0x08 | FrameID (0x00) | AT Command (1byte) | Parameter Value (nbytes - optional)

**FrameID** : se 0 - nao requer resposta.      

### AT RESPONSE

0x88 | FrameID (1byte) | AT Command (1byte) | Status (1byte) |  Parameter Value (nbytes - optional)

**status**: 
* 0x00 : OK;
* 0x01 : ERROR;
* 0x02 : invalid command;
* 0x03 : invalid parameter;
* 0x04 : Tx Failure;

### ZigBee Transmit Request (send)

0x10 | FrameID (1byte) | Dest. Address 64bits (8bytes) | Dest. Address 16bits (2bytes) | Broadcast Radius (1byte) | Options (1byte) | RF data (n bytes)

**FrameID** : se 0 - nao requer resposta.      
**Broadcast Radius** : numero maximo de saltos que pode fazer num broadcast.         
**Options** :            
* 0x00 - None;
* 0x01 - Disable ACK;
* 0x20 - Ativa encriptaçao APS;
* 0x40 - Extended Timout;

### ZigBee Explicit RX indicator (received) 

0x91 | Source Address 64bits (8bytes) | Source Address 16bits (2bytes) | Source Endpoint (1byte) | Dest. Endpoint (1byte) | ClusterID (2bytes) | ProfileID (2bytes) | ReceiveOption(1byte) | Receive Data (n bytes)

