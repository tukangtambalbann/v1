## 🚀 TUKANGTAMBALLBAN SCRIPT

Tampilan utama dari aplikasi ini dirancang agar mudah digunakan dan responsif, memberikan pengalaman pengguna yang maksimal.


### INSTALL SCRIPT 

```
apt install -y && apt update -y && apt upgrade -y && wget -q https://raw.githubusercontent.com/tukangtambalbann/v1/refs/heads/main/install.sh && chmod +x install.sh && ./install.sh
```

## UPDATE SCRIPT
```
wget -q https://github.com/hokagelegend9999/install/raw/refs/heads/main/install.sh && chmod +x install.sh && ./install.sh
```

### SUPPORT OS LINUX
- UBUNTU 20.04.05
- DEBIAN 10


### mendapatkan akses root ke vps mu

``````

  wget -qO- -O aksesroot.sh https://raw.githubusercontent.com/hokagelegend9999/alpha.v2/refs/heads/main/aksesroot.sh && bash aksesroot.sh



#### DOWNGRADE XRAY 


```
sudo systemctl stop xray
sudo mv /usr/local/bin/xray /usr/local/bin/xray.bak.v25.10
wget https://github.com/XTLS/Xray-core/releases/download/v25.1.30/Xray-linux-64.zip
unzip Xray-linux-64.zip
sudo mv xray /usr/local/bin/xray
sudo chmod +x /usr/local/bin/xray
/usr/local/bin/xray version
sudo systemctl start xray
sudo systemctl enable xray
sudo systemctl status xray
sudo journalctl -u xray -f

```


