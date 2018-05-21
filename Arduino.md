# Arduino Wiring

## Power 
5V via 5V Output connector to avoid Dropout regulator

## ICSP
![ICSP](https://sysexit.files.wordpress.com/2013/02/icsp_pinout1.png)

| Funktion      | ICSP          | RP Pin | RP GPIO |
| ------------- |:-------------:|:------:|--------:|
| MOSI          |       4       |   16   | GPIO23  | 
| MISO          |       1       |   12   | GPIO12  | 
| Clock (SCK)   |       3       |   18   | GPIO18  | 
| Reset (RST)   |       5       |   32   | GPIO32  | 

## Break
Arduino GPIO4

## Motor
| Arduino | Motor |
|---------|-------|
| GPIO05  | Right |
| GPIO06  | Left  |

## Battery
A0 via Voltage devider

## Ultrasonic
| Arduino | Sensorpositon       |
|---------|---------------------|
| GPIO20  | Front Center Front  |
| GPIO21  | Front Center Down   |
| GPIO22  | Front Left   Front  |
| GPIO23  | Front Left   Down   |
| GPIO24  | Front Right  Front  |
| GPIO25  | Front Right  Down   |
| GPIO26  | Back  Center Front  |
| GPIO27  | Back  Center Down   |
| GPIO28  | Back  Left   Front  |
| GPIO29  | Back  Left   Down   |
| GPIO30  | Back  Right  Front  |
| GPIO31  | Back  Right  Down   |

## Odometie
| Arduino | Wheel  |
|---------|--------|
| GPIO20  | Left   |
| GPIO21  | Right  |
