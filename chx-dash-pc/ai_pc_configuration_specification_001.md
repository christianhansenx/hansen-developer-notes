# chx-dash-pc specification 001

## Project mission

- A dash board PC for kitchen which can be used by anybody of the household

## Hardware (available)

- PC: Barebone Glovary Fanless Industrial Mini PC J6412
- HDD: TRANZIP NVMe PCIe Gen 4.0x4 TR-S580-1.0TB
- RAM: crucial by Micron 32GB DDR4-3200 SODIMM 1.2V CL22
- Monitor: touch screen, HDMI 1920 x 1080 + USB-C touch
- USB remote control: G20S Pro Voice Air Remote with number buttons
- USB keyboard with mouse roller - only for installation and maintenance tasks

## HW Connections

- Ethernet
- Audio to USB loudspeakers

## OS configuration

- Linux e.g. Ubuntu
- encrypted HD
- default booting as public user into kiosk mode dash board, no password, anybody can use it
- kiosk mode with dash board including web interface to rpi volumio music streamers device on local network volumio-kitchen.local and volumio-bedroom.local
- remote controller can control kiosk browser and use the number keys as functions and navigation
- remote access to the pc and also remote of the kiosk dash board
- kiosk app can open documents on google drive
- access to open google account which can be use by anybody, not fatal if get hacked
- I can login on pc and remote to pc as super user with root rights
- When using the PC as super user it shall be very easy to log out and also automatic count down timer for locking the PC when used as super user, the timer can easily be restarted

## Kiosk dash board

- A configurable web interface dash board supporting any kind of web links and devices like volumio

## Long term wishes

Some features the system should be prepared for.

- Several volumio streamers in docker running directly on the PC

