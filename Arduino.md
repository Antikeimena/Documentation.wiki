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

## GPS
Hardware Serial 3
https://github.com/SlashDevin/NeoGPS/blob/master/extras/doc/Data%20Model.md#usage

## Battery
A0 via Voltage devider

| Real    | Devider    | ADC  | 
|---------|------------|------|
| 17.54   | 5.00       | 4095 |
|  15     | 4.28       | 3484 |
|  12     | 3.43       | 2792 |
|  10     | 2.85       | 2334 |
|   1     | 0.285      |  232 |
| 0.00431 | 0.00122844 |    1 | 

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

## Compile new firmware
Build docker container for compilation
``` bash
docker build -t ansi/antikeimena-firmwarebuilder .
docker push ansi/antikeimena-firmwarebuilder
```

Use the docker image
```bash
docker run -it --rm -v ${PWD}:/host ansi/antikeimena-firmwarebuilder
```

## Upload hex file to arduino from desktop
```bash
platformio run --target upload
```
or
```bash
/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -v -patmega2560 -cwiring -P/dev/cu.wchusbserial1410 -b115200 -D -Uflash:w:/Users/ansi/development/antikeimena/arduino/firmware/sisyphus.hex:i
```

## Upload hex file to arduino from raspi
```bash
cd /host/sisyphus/scripts
check_and_update_arduino.sh
```

## Hardware
http://www.virten.net/2017/03/vmware-homeserver-esxi-on-7th-gen-intel-nuc-kaby-lake/

