# v.systems Mainnet Node Setup

## Operating System

v.systems supports Ubuntu 18.04.  You may be able to get it to work elsewhere, but we **support** Ubuntu 18.04.  This document assumes that you've provisioned a server somewhere in the cloud, or if using bare metal, have installed the latest Ubuntu 18.04 on your server. 

## Install Oracle JDK Version 8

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

## Compile and install v.systems

We're putting together a bash script, but if you just copy and paste all of this into your terminal, it will compile and install v.systems for you.  

```
# GO HOME
cd ~/

# UPDATE YOUR MACHINE FOR SECURITY
sudo apt update
sudo apt upgrade

# INSTALL SBT
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
sudo apt-get update
sudo apt-get install sbt

# GET SOURCE CODE
git clone https://github.com/virtualeconomy/v-systems

# BUILD
cd v-systems
sbt packageAll

# INSTALL
cd target
sudo dpkg --ignore-depends=java8-runtime-headless -i vsys_0.2.2_all.deb
```

**note**: If you're building testnet and want appropriate .deb files, you should replace `sbt packageALL` with `sbt -Dnetwork=testnet packageAll`.  The JAR file works for both testnet and mainnet if properly configured. 


## Configuration

Now it's time to check your vsys config! It's embedded into the deb package and unpacked to `/usr/share/vsys/conf/vsys.conf` and symlinked to `/etc/vsys/vsys.conf`. Please read [[V Systems Mainnet Node Configuration File]] and edit your vsys config with caution.

The default vsys directory (for wallet, blockchain and other node files) is `/var/lib/vsys/.vsys/`. If you want to change vsys directory, you should change **directory** in `/etc/vsys/vsys.conf` 

```
sudo vi /etc/vsys/vsys.conf
```
```
vsys {
  directory = <set to your path>
  logging-level = DEBUG
  ...
```

## Start the node!
Systemd users can start the node with 

```
sudo systemctl start vsys 
```
 
 and enable autoload on start with 
 
```
sudo systemctl enable vsys
```

You can find vsys app logs in journald:

```
journalctl -u vsys.service -f
```

## Running Tests

Execute 

`sbt test`

**Note**

If you prefer to work with _SBT_ in the interactive mode, open it with settings:
```bash
SBT_OPTS="${SBT_OPTS} -Xms512M -Xmx1536M -Xss1M -XX:+CMSClassUnloadingEnabled" sbt
```

to solve the `Metaspace error` problem.

