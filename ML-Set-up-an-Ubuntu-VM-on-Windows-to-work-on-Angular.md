### Create the Ubuntu VM ###
Install Virtual Box + extension pack from https://www.virtualbox.org/wiki/Downloads  
Download latest Ubuntu VM from http://virtualboxes.org/images/ubuntu/  
Launch VM and then from menu: `Devices -> Install ???`  
Restart the VM

### Git ###
```
sudo apt-get install git
``` 
Then configure global user name and email:
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```
### Node.js v0.12 ###
```
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_0.12 | sudo bash -
sudo apt-get install -y nodejs
```

### Windows visual studio code ###
```
sudo add-apt-repository ppa:ubuntu-desktop/ubuntu-make
sudo apt-get update && sudo apt-get install ubuntu-make
umake web visual-studio-code
```

### Chrome dev channel ###
Download and install from https://www.google.com/chrome/browser/desktop/index.html?platform=linux&extra=devchannel  

### Dart ###
SDK + Dartium, see instructions here: https://www.dartlang.org/downloads/linux.html  
  
For Dartium:
```
cd /lib/x86_64-linux-gnu/
sudo ln -sf libudev.so.1 libudev.so.0
```

### Environment ###
Edit `~/.profile` to:
- add Chrome's env variable : `export CHROME_CANARY_BIN="path/to/chrome-dev/folder"`, e.g `export CHROME_CANARY_BIN="/usr/bin/google-chrome"`
- add Dartium's env variable: `export DARTIUM_BIN="path/to/dartium/folder/chrome"`, e.g. `export DARTIUM_BIN="/home/ubuntu/Dev/dartium/chrome"`
- add dart-sdk's bin to PATH: `export PATH="/path/to/dart/bin:$PATH"`, e.g. `export PATH="/usr/lib/dart/bin:$PATH"`

### Access VM from host ###
In Virtual Box, configure 2 network cards:  
1) NAT (default), so that VM can access the network
2) Host-only, so that the VM can be accessed from host   
To access files, set up regular file sharing in the VM.

Port forwarding for Karma:
Add: `C:\WINDOWS\system32>netsh interface portproxy add v4tov4 listenport=9876 connectport=9876 connectaddress=<ip.of.vm>`  
Remove: `netsh interface portproxy delete v4tov4 listenport=9876`

### Angular ###
Clone your fork or the master repo, then:
```
sudo npm install -g gulp protractor karma-cli
sudo npm install
```