# Starting points
- Centos 6.5, minimal iso
- Virtualbox
- code repositories as seen on 6.01

# OS Installation
- no special comments
- DHCP for eth0

# Installation phase

## getting required linux tools
```
yum install wget vim
```

## disable selinux
```
vim /etc/selinux/config  # change to SELINUX=disabled 
```

## getting Invenio deployment script
```
wget https://raw.github.com/SimpleStore/invenio-scripts/master/install/install-invenio-deps-rh.sh
bash install-invenio-deps-rh.sh
```

