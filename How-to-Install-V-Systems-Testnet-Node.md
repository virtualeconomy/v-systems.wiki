This page is for testnet.  Our latest testnet runs the Fermat release of our software.  This guide assumes that you're using a "fresh" ubuntu 18.04 Virtual Machine and also provides directions for setting up the VSYS testnet on a machine using the Java JAR executable.  Both binaries are available for download [here](https://github.com/virtualeconomy/v-systems/releases)


### Install Testnet with the .deb installer

```
apt install openjdk-8-jre
wget https://github.com/virtualeconomy/v-systems/releases/download/v0.3.0/v_systems_0.3.0_testnet.deb
dpkg -i v_systems_0.3.0_testnet.deb
```


# Installation from deb package
There are two types of deb packages of vsys nodes: with upstart loader and system loader.



```
sudo dpkg -i vsys*.deb
```
Now it's time to check your vsys config! 

Upstart users can start the node with 

```
sudo service vsys start 
```
and enable autoload on start with 

```
sudo update-rc.d vsys defaults
```
You can find vsys app logs in /var/log/upstart/ folder like that 

```
tail -f /var/log/upstart/vsys.log
```

Default vsys directory (for wallet, blockchain and other node files) is `/var/lib/vsys/.vsys/`. If you want to change vsys directory, you should change **directory** in `/etc/vsys/vsys.conf`.

```
sudo vi /etc/vsys/vsys.conf
```
```
vsys {
  directory = <set to your path>
  logging-level = DEBUG
  ...
```

## Installation from Systemd deb package
You should use the deb with Systemd if you have an operating system **Ubuntu >= 15.04** or **latest Debian releases**.

Just download latest vsys deb and install it with 

```
sudo dpkg -i vsys*.deb
```

Now it's time to check your vsys config! It's embedded into the deb package and unpacked to /usr/share/vsys/conf/vsys.conf and symlinked to /etc/vsys/vsys.conf. Please read [[V Systems Testnet Node Configuration File]] and edit vsys config with caution.

Systemd users can start the node with 

```
sudo systemctl start vsys.service 
```
 
 and enable autoload on start with 
 
```
sudo systemctl enable vsys.service
```

Systemd users can find vsys app logs in journald storage like that 

```
journalctl -u vsys.service -f
```
You can read about journald tips here.

Default vsys directory (for wallet, blockchain and other node files) is /var/lib/vsys/.vsys/. If you want to change vsys directory, you should change **directory** in /etc/vsys/vsys.conf 

```
sudo vi /etc/vsys/vsys.conf
```
```
vsys {
  directory = <set to your path>
  logging-level = DEBUG
  ...
```

# Installation for advanced users
Download or build latest version of `vsys.jar` and required configuration file for testnet to any folder, for example `/opt/vsys`.

Check out the configuration file, it is very important!!! On this depends the safety of your wallet and money.

Just open it via your favorite text editor, read the documentation of the configuration file.

Then start console, navigate to the folder with the jar file with the command 
```
cd /opt/vsys
```
and start vsys node with command 
```
java -jar vsys.jar vsys-config.conf
```
Now you can write a script to run every node, which you like and use it! I hope it's worth it!