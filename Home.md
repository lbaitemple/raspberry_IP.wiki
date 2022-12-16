Welcome to the raspberry_IP wiki!

```
sudo apt update && sudo apt upgrade -y
sudo apt-get install python3-pip python3-pil  i2c-tools git -y
sudo pip3 install Adafruit_GPIO Adafruit_SSD1306 Adafruit_BBIO

git clone  -b python3 https://github.com/lbaitemple/ubuntu_server_rpi
sudo cp ubuntu_server_rpi/newtest2.sh /root/test2.sh
sudo cp ubuntu_server_rpi/stats.py /root/
sudo chmod +x /root/test2.sh

sudo systemctl enable systemd-networkd-wait-online.service

sudo cp ~/ubuntu_server_rpi/ipaddress.service /lib/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable  ipaddress
sudo systemctl start  ipaddress
```
