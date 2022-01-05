This is how to run standalone SNMP probe on Hytera repeater (tested with RD985 and RD985S)

with R9.0 (RD985)
```
> python3 -m hytera_homebrew_bridge.lib.snmp 192.168.22.18

... debug output snipped ...
                                                   
DEBUG:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
DEBUG:SNMP:PSU Voltage                                             | 1080317761 mV
DEBUG:SNMP:PA Temperature                                          | 51777 m°C
DEBUG:SNMP:VSWR                                                    | 0 dB
DEBUG:SNMP:TX Forward Power                                        | 0 mW
DEBUG:SNMP:TX Reflected Power                                      | 0 mW
DEBUG:SNMP:RSSI TS1                                                | -200 dB
DEBUG:SNMP:RSSI TS2                                                | -200 dB
DEBUG:SNMP:Repeater Model                                          | RD985
DEBUG:SNMP:Repeater Model Identification                           | RD985-00000000-000000-U1-0-F
DEBUG:SNMP:Repeater Firmware                                       | A9.00.08.308.iM
DEBUG:SNMP:Repeater Radio Data (RCDB)                              | D9.00.07.210.iM
DEBUG:SNMP:Repeater Serial No.                                     | 12320A0312
DEBUG:SNMP:Radio Alias (Callsign)                                  | OK0GAM
DEBUG:SNMP:Repeater ID                                             | 420622
DEBUG:SNMP:Current Channel Zone (0=DIGITAL, 1=ANALOG, 2=MIXED)     | 0
DEBUG:SNMP:Current Channel Name                                    | OK0GAM T1
DEBUG:SNMP:TX Frequence                                            | 430525000 Hz
DEBUG:SNMP:RX Frequence                                            | 430425000 Hz
DEBUG:SNMP:Work Status (0=RECEIVE, 1=TRANSMIT)                     | 0
DEBUG:SNMP:Current Zone Alias                                      | D322
DEBUG:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
```

and with R9.2 (RD985S)

```
> python3 -m hytera_homebrew_bridge.lib.snmp 192.168.22.10

... debug output snipped ...
                                                   
DEBUG:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
DEBUG:SNMP:PSU Voltage                                             | 2463717185 mV
DEBUG:SNMP:PA Temperature                                          | 55361 m°C
DEBUG:SNMP:VSWR                                                    | 0 dB
DEBUG:SNMP:TX Forward Power                                        | 0 mW
DEBUG:SNMP:TX Reflected Power                                      | 0 mW
DEBUG:SNMP:RSSI TS1                                                | -200 dB
DEBUG:SNMP:RSSI TS2                                                | -200 dB
DEBUG:SNMP:Repeater Model                                          | RD985S
DEBUG:SNMP:Repeater Model Identification                           | RD985-0000000S-000000-V1-0-U
DEBUG:SNMP:Repeater Firmware                                       | A9.02.03.006
DEBUG:SNMP:Repeater Radio Data (RCDB)                              | D9.02.03.003.iM
DEBUG:SNMP:Repeater Serial No.                                     | R214230039
DEBUG:SNMP:Radio Alias (Callsign)                                  | OK0DEL
DEBUG:SNMP:Repeater ID                                             | 420623
DEBUG:SNMP:Current Channel Zone (0=DIGITAL, 1=ANALOG, 2=MIXED)     | 0
DEBUG:SNMP:Current Channel Name                                    | OK0DEL T1
DEBUG:SNMP:TX Frequence                                            | 140125000 Hz
DEBUG:SNMP:RX Frequence                                            | 140025000 Hz
DEBUG:SNMP:Work Status (0=RECEIVE, 1=TRANSMIT)                     | 0
DEBUG:SNMP:Current Zone Alias                                      | D322
DEBUG:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
```