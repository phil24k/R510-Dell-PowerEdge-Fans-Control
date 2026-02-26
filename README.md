# R510-Dell-PowerEdge-Fans-Control
Control your R510 Server Fans 

Instruction:

install ipmitool via apt repo.

Set to manual mode before using the script:
$ ipmitool raw 0x30 0x30 0x01 0x00
