## ZP00
Used to be a mess, but we cleaned it up
### Main rack

| **Device**                           | **Port** | **Connection**                       |
| ------------------------------------ | -------- | ------------------------------------ |
| FORTINET Fortigate 40F (ZP00 ROUTER) | GeWAN    | Starlink                             |
|                                      | Ge1      | Cisco-Switch-48-ZP00                 |
|                                      | Ge2      | ISP Datagroup (Fiber)                |
|                                      | Ge3      | ISP Kyivstar (Fiber)                 |
| Cisco-2960-48-ZP00                   | Fe0/46   | ATM                                  |
|                                      | Ge0/0    | FORTINET Fortigate 40F (ZP00 ROUTER) |
|                                      | Fe0/47   | Venbest                              |
|                                      | Fe0/48   | Cisco-2960-24 ZP00                   |
| Cisco-2960-24 ZP00                   | Fe0/3    | Cisco-2960-48 ZP00                   |
