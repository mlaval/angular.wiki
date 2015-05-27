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
SDK, see instructions here: https://www.dartlang.org/downloads/linux.html  
```
# Enable HTTPS for apt.
$ sudo apt-get update
$ sudo apt-get install apt-transport-https
# Get the Google Linux package signing key.
$ sudo sh -c 'curl https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add -'
# Set up the location of the stable repository.
$ sudo sh -c 'curl https://storage.googleapis.com/download.dartlang.org/linux/debian/dart_stable.list > /etc/apt/sources.list.d/dart_stable.list'
$ sudo apt-get update
```

### Angular ###
Clone your fork or the master repo, then:
```
npm install -g gulp protractor karma-cli
npm install
```