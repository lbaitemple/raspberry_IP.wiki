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

ROS2
```
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings

sudo apt install software-properties-common -y


```


micro_ros_raspberrypi_pico_sdk
```
sudo apt install cmake g++ gcc-arm-none-eabi doxygen libnewlib-arm-none-eabi git python3

```