Work in progress

```
$ curl -sS https://???/pubkey.gpg | sudo apt-key add -
$ echo "deb [arch=armhf] https://???/debian stable main" | sudo tee /etc/apt/sources.list.d/pidp11.list
$ sudo apt-get update
```
