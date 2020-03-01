These are instructions for installing the unofficial debian/raspbian packages for PiDP-11 on a Raspberry PI (buster).

* PiDP-11: https://obsolescence.wixsite.com/obsolescence/pidp-11
* Official installation instructions: https://obsolescence.wixsite.com/obsolescence/pidp-11-how-to-use

## Prepare your Raspberry PI

To avoid any confusion with the official PiDP-11 installation, **start with a fresh [installation of Raspbian](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)!**

Follow the the [documentation](https://www.raspberrypi.org/documentation/) at raspberrypi.org and install and configure your PI until you have a basic working system with networking.

## Preparations for installing the unofficial packages

Add the package repository for unofficial debian packages

```
$ curl -sS https://deb.rpg.fi/pubkey.gpg | sudo apt-key add -
$ echo "deb [arch=armhf] https://deb.rpg.fi/debian unstable main" | sudo tee /etc/apt/sources.list.d/pidp11.list
$ sudo apt-get update
```

Enable the rpcbind service, which is needed by blinkenlightd.

```
$ sudo systemctl enable rpcbind
```

## Install the the unofficial debian packages

If adding the repository was successful, proceed with installing simh (PDP-11 emulator) and blinkenlightd-pidp11 (panel driver).

```
$ sudo apt-get update && sudo apt-get install simh blinkenlightd-pidp11
```

## Verify the installation

Check that the blinkenlightd process was successfully started and running:

```
$ sudo systemctl is-active blinkenlightd-pidp11
active
```

If the above command doesn't show the process as active, try the following:

```
$ sudo systemctl enable rpcbind && sudo systemctl start rpcbind
$ sudo systemctl start blinkenlightd-pidp11 && sleep 5 && sudo systemctl status blinkenlightd-pidp11
```

## Test the installation

To test the installation, you can run a simple led pattern program:

```
$ mkdir -p ~/simh-instances/idled
$ curl -o ~/simh-instances/idled/idled.ini https://gist.githubusercontent.com/desaster/4dd654376ff2f3aa73625c571e539b83/raw/4db141577059b64e2df1fe47181f5e0d6795c45d/idled.ini
$ cd ~/simh-instances/idled
$ pdp11 idled.ini
```

If things went good, your PiDP-11 should have a nice led pattern going.