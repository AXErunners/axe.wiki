# Source code deployment

To start AXE masternode on a dedicated server you will need: 
* 1000 AXE collateral
* server with Ubuntu 18 and static IP ([Vultr](https://www.vultr.com/?ref=7231821))
* Axe Core on local machine
* basic Linux skills

_This guide covers masternode deployment on VPS with Ubuntu 18.04_

#### Local environment
Setup your local Axe wallet and let it sync with the network. After downloading the blockchain you can create masternode address with the key. Open debug console to enter `masternode genkey` and `getaccountaddress mn`. Send 1000 AXE to just generated `mn` address.

#### VPS
Next, you need to prepare your server for masternode deployment. Use following commands to open ports for AXE network traffic:

```
sudo apt-get install ufw
sudo ufw allow ssh/tcp
sudo ufw limit ssh/tcp
sudo ufw allow 9937/tcp
sudo ufw allow 9936/tcp
sudo ufw allow 9337/tcp
sudo ufw logging on
sudo ufw disable
sudo ufw enable
```

Follow these steps to create new user:

```
adduser XXX
sudo usermod -aG sudo XXX
```

Check your new user account and secure ssh if needed.

Now it is time to install `axed` on VPS. Follow [this](https://github.com/AXErunners/axe/blob/master/doc/build-unix.md) guide to build proper configuration for your server.<br />
Start the node with `axed -daemon` for a minute and close it with `axed-cli stop`. Navigate to `.axecore` datadir and edit `axe.conf` to add following settings:
```
#- - - -
rpcuser=XXX
rpcpassword=XXX
rpcallowip=127.0.0.1
rpcport=9337
#- - - -
listen=1
server=1
daemon=1
maxconnections=64
#- - - -
masternode=1
masternodeprivkey=XXX
externalip=XXX.XXX.XXX.XXX
```
* `rpcuser/password` might be random <br />
* `externalip` is your VPS static address<br />
* `masternodeprivkey` is generated with `masternode genkey`

Start Axe daemon with `axed` and let it sync with the network. While Axe daemon is syncing, go back to your **local** machine and edit `masternode.conf` in datadir. Replace the content with your masternode's _IP_:9937, _address_ and _key_ that you generated earlier. [Example](https://github.com/AXErunners/axe/blob/master/doc/masternode_conf.md)

Now it's time to finish VPS node setup. Navigate to `.axecore` datadir and enter:
```
sudo apt-get update
sudo apt-get install git python-virtualenv 
sudo apt-get install virtualenv
git clone https://github.com/AXErunners/sentinel.git
cd sentinel
virtualenv venv
venv/bin/pip install -r requirements.txt
```
Start your masternode from the local wallet. This is when you begin testing its current status. Enter `venv/bin/python bin/sentinel.py`. If the node still syncing - you will see "axed not synced with network! awaiting full sync before running Sentinel.".

Wait until the process is finished (check status with `axe-cli mnsync status`). After the wallet will download the blockchain, test Sentinel again with `venv/bin/python bin/sentinel.py`. If nothing's returned, add crontab entry with `crontab -e` and insert following line:
```
* * * * * cd /home/YOURUSERNAME/.axecore/sentinel && ./venv/bin/python bin/sentinel.py 2>&1 >> sentinel-cron.log
```
At this point status of the masternode should change to `PRE_ENABLED`. In other cases try to restart VPS daemon and then Start from the local wallet.

If you need to update your masternode to current version - follow these steps:
* stop the masternode
* build new version and install it with `sudo make install`
* let updated daemon sync with the network
* restart updated masternode from your local wallet
- - -
### Binary deployment

To deploy AXE masternode on VPS you need to create private key in your local wallet that would be a control wallet for your masternode park. Open AXE Core and enter the following in the `Debug Console`:

```
masternode genkey
```

This is your private key that you will place into the `axe.conf` on your masternode.

Now generate new address `mn1` and send 1000 AXE collateral.

```
getaccountaddress mn1
```

Grab output with

```
masternode outputs
```

Open Masternode configuration file and replace the example with your node's IP, private key and tx output from previous command.

#### Prepare

Now login on your VPS with and create new user if its a fresh VPS instance (root login).

```
adduser axerunner
usermod -aG sudo axerunner
su axerunner
cd ~
```

Tune security:

```
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install ufw fail2ban
sudo ufw allow ssh/tcp
sudo ufw limit ssh/tcp
sudo ufw allow 9937/tcp
sudo ufw allow 9337/tcp
sudo ufw logging on
sudo ufw disable
sudo ufw enable
```

Install dependencies:

```
sudo apt-get install python virtualenv git unzip pv
```

#### Download

```
cd ~ && git clone https://github.com/axerunners/axerunner
```

#### Install

```
axerunner/axerunner install
```

##### Post

Follow the instructions in `axerunner` - install sentinel with `axerunner/axerunner install sentinel` and insert masternode private key in the `axe.conf`.
- - -
[Detailed guide](https://github.com/AXErunners/axe/wiki/Detailed-guide:-Masternodes)<br />
For more information check with official [Slack](https://axe-slack.herokuapp.com)/[Discord](https://discord.gg/RKE5PD9)