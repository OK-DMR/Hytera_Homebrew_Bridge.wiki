This is how to run standalone SNMP probe on Hytera repeater (tested with RD985 and RD985S)

with R9.0 (RD985)
```
> python3 -m okdmr.hhb.snmp 192.168.22.18
INFO:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
INFO:SNMP:IP Address                                              | 192.168.22.18 (port 0)
INFO:SNMP:PSU Voltage                                             | 4008597057 mV
INFO:SNMP:PA Temperature                                          | 61505 m°C
INFO:SNMP:VSWR                                                    | 0 dB
INFO:SNMP:TX Forward Power                                        | 0 mW
INFO:SNMP:TX Reflected Power                                      | 0 mW
INFO:SNMP:RSSI TS1                                                | -200 dB
INFO:SNMP:RSSI TS2                                                | -200 dB
INFO:SNMP:Repeater Model                                          | RD985
INFO:SNMP:Repeater Model Identification                           | RD985-00000000-000000-U1-0-F
INFO:SNMP:Repeater Firmware                                       | A9.00.08.308.iM
INFO:SNMP:Repeater Radio Data (RCDB)                              | D9.00.07.210.iM
INFO:SNMP:Repeater Serial No.                                     | 12320A0312
INFO:SNMP:Radio Alias (Callsign)                                  | OK0GAM
INFO:SNMP:Repeater ID                                             | 420622
INFO:SNMP:Current Channel Zone (0=DIGITAL, 1=ANALOG, 2=MIXED)     | 0
INFO:SNMP:Current Channel Name                                    | OK0GAM T1
INFO:SNMP:TX Frequence                                            | 437525000 Hz
INFO:SNMP:RX Frequence                                            | 430425000 Hz
INFO:SNMP:Work Status (0=RECEIVE, 1=TRANSMIT)                     | 0
INFO:SNMP:Current Zone Alias                                      | D322
INFO:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
```

and with R9.2 (RD985S)

```
> python3 -m okdmr.hhb.snmp 192.168.22.10
INFO:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
INFO:SNMP:IP Address                                              | 192.168.22.10 (port 0)
INFO:SNMP:PSU Voltage                                             | 1080317761 mV
INFO:SNMP:PA Temperature                                          | 61505 m°C
INFO:SNMP:VSWR                                                    | 0 dB
INFO:SNMP:TX Forward Power                                        | 0 mW
INFO:SNMP:TX Reflected Power                                      | 0 mW
INFO:SNMP:RSSI TS1                                                | -200 dB
INFO:SNMP:RSSI TS2                                                | -200 dB
INFO:SNMP:Repeater Model                                          | RD985S
INFO:SNMP:Repeater Model Identification                           | RD985-0000000S-000000-V1-0-U
INFO:SNMP:Repeater Firmware                                       | A9.02.03.006
INFO:SNMP:Repeater Radio Data (RCDB)                              | D9.02.03.003.iM
INFO:SNMP:Repeater Serial No.                                     | R214230039
INFO:SNMP:Radio Alias (Callsign)                                  | OK0DEL
INFO:SNMP:Repeater ID                                             | 420623
INFO:SNMP:Current Channel Zone (0=DIGITAL, 1=ANALOG, 2=MIXED)     | 0
INFO:SNMP:Current Channel Name                                    | OK0DEL T1
INFO:SNMP:TX Frequence                                            | 145125000 Hz
INFO:SNMP:RX Frequence                                            | 144025000 Hz
INFO:SNMP:Work Status (0=RECEIVE, 1=TRANSMIT)                     | 0
INFO:SNMP:Current Zone Alias                                      | D322
INFO:SNMP:-------------- REPEATER SNMP CONFIGURATION ----------------------------
```