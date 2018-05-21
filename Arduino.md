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