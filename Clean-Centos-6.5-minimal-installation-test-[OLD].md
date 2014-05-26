# Starting points
- Centos 6.5, minimal iso
- Virtualbox
- code repositories as seen on 6.01

# OS Installation
- no special comments
- DHCP for eth0

# Installation phase
```
# let's build in /root because we can
cd /root
```
## Getting required linux tools
```
yum install wget vim
```

## Disable selinux
```
vim /etc/selinux/config  # change to SELINUX=disabled 
# reboot to activate 
```

## Invenio deployment script
```
wget https://raw.github.com/SimpleStore/invenio-scripts/master/install/install-invenio-deps-rh.sh
bash install-invenio-deps-rh.sh

# get installer scripts
wget https://raw.github.com/SimpleStore/invenio-scripts/master/install/wipe-and-install-invenio-rh.sh
wget https://raw.github.com/SimpleStore/invenio-scripts/master/install/invenio-local.conf
wget https://raw.github.com/SimpleStore/invenio-scripts/master/install/collections.sql
wget https://raw.github.com/SimpleStore/invenio-scripts/master/install/start-daemons-rh.sh
# run installation, a lengthy process
bash wipe-and-install-invenio-rh.sh
```

## B2Share installation
```
git clone https://github.com/SimpleStore/simplestore.git
cd simplestore
deployment/deploy_overlay-rh.sh # to get overlay code in place
# browser now shows https://www.dropbox.com/s/agan9xkdwvjiebz/Screenshot%202014-01-08%2018.46.12.png
```

## start daemons
```
cd /root
bash start-daemons-rh.sh
```