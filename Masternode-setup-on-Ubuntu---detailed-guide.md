To start AXE masternode on a dedicated server you will need: 
* 1000 AXE collateral
* server with Ubuntu (16.04) and static IP ([Vultr](https://www.vultr.com/?ref=7231821))
* Axe Core on local machine
* basic Linux skills

#### Setup VPS

If you logged in as root - switch to dedicated user AXERUNNER:
```
adduser axerunner
usermod -aG sudo axerunner
su axerunner
```
Prepare the system:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install git python-virtualenv virtualenv fail2ban 
sudo apt-get install uwf
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
sudo apt-get install libboost-all-dev
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
sudo apt-get install libminiupnpc-dev libzmq3-dev
```

#### Install AXE on VPS
```
git clone https://github.com/axerunners/axe
cd axe && cd depends && make
cd .. && ./autogen.sh && ./configure --without-gui && make && sudo make install