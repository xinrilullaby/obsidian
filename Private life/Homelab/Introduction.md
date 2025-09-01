## The homelab
Connect via `gecko.local:9090` or `s0.home.cloud:9090` for web interface.

|                 |                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------ |
| IP Address      | 10.0.1.2                                                                                         |
| Hostname        | `gecko`                                                                                          |
| FQDN            | `s0.home.cloud`                                                                                  |
| Management port | `9090`                                                                                           |
| Jellyfin port   | `8096`                                                                                           |
| Shared storage  | Samba share; path: `/mnt/samba-data` for LVM mountable from `/dev/mapper/datacenter-samba--data` |


## Homelab hostname
Every reboot hostname resets to what is described in `/etc/sysctl/local.conf`
