# Watchdog
From [datenreise.de](https://www.datenreise.de/raspberry-pi-stabiler-24-7-dauerbetrieb/):

The Raspi has a built-in watchdog we can use to reboot the system in case it doesn't not respond anymore.

## Install watchdog and load kernel module
```
sudo apt-get install watchdog
sudo modprobe bcm2835_wdt
echo "bcm2835_wdt" | sudo tee -a /etc/modules
```

## Edit the config file
`sudo nano /etc/watchdog.conf`

Uncomment the following lines:
```ini
watchdog-device        = /dev/watchdog
max-load-1             = 24
```
 ## Edit the service script
`sudo nano /lib/systemd/system/watchdog.service`

It should contain
```ini
[Install]
WantedBy=multi-user.target
```

## Enable and start watchdog service
```
sudo systemctl enable watchdog.service
sudo systemctl start watchdog.service
```
