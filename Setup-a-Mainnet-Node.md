# Operating System

v.systems supports Ubuntu 18.04.  You may be able to get it to work elsewhere-- mac, centos, or other versions of Ubuntu, but we **support** Ubuntu 18.04.  This document assumes that you've provisioned a server somewhere in the cloud, or if using bare metal, have installed the latest Ubuntu 18.04 on your server. 

# Install Oracle JDK Version 8

* On your desktop or laptop, visit the [Oracle Downloads Page](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
* Login
* Download the Linux x64 tar.gz file to your laptop or desktop
* Use scp to copy the file with a name like `jdk-8u241-linux-x64.tar.gz` to your server like: scp yourusername@youripaddress:/home/yourusername/

Once the file is copied to your server, we've made this into a bit of a copy/paste for you.  We give credit to Fosstechnix for their guide, which you can find [here](https://www.fosstechnix.com/install-oracle-java-8-on-ubuntu/) if you run into any issues.  

* SSH into your server and go to the folder where `jdk-8u241-linux-x64.tar.gz` is stored.  You should find it right in your home folder. 

```
sudo mkdir  -p /opt/jdk
sudo cp -rf jdk-8u241-linux-x64.tar.gz /opt/jdk/
cd /opt/jdk/
sudo tar -zxf jdk-8u241-linux-x64.tar.gz
sudo update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_241/bin/java 100
sudo echo "JAVA_HOME=/opt/jdk/jdk1.8.0_241" >> /etc/environment
sudo echo "JRE_HOME=/opt/jdk/jdk1.8.0_241/jre" >> /etc/environment
source /etc/environment
java -version
```
After you've run all of that, you should see:

```
java version "1.8.0_241"

Java(TM) SE Runtime Environment (build 1.8.0_241-b07)

Java HotSpot(TM) 64-Bit Server VM (build 25.241-b07, mixed mode) 
```




## Installation from a freshly-compiled deb

```
sudo dpkg -i vsys*.deb
```

Now it's time to check your vsys config! It's embedded into the deb package and unpacked to /usr/share/vsys/conf/vsys.conf and symlinked to /etc/vsys/vsys.conf. Please read [[V Systems Mainnet Node Configuration File]] and edit vsys config with caution.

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
Download or build latest version of `vsys.jar` and required configuration file for mainnet to any folder, for example `/opt/vsys`.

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