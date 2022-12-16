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
sudo apt install -y apt-transport-https ca-certificates curl gnupg2 software-properties-common
curl -fsSL https://download.docker.com/linux/$(. /etc/os-release; echo "$ID")/gpg | sudo apt-key add -
echo "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/$(. /etc/os-release; echo "$ID") $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y --no-install-recommends docker-ce cgroupfs-mount
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker pi
sudo systemctl reboot

sudo apt update
sudo apt install python3-pip libffi-dev
sudo pip3 install docker-compose

docker pull isrlab/ros2_dashing_rpi:full
```

xwindow
```
sudo apt install xserver-xorg raspberrypi-ui-mods -y
sudo apt-get install xrdp iptables -y
sudo cp /etc/iptables/rules.v4 /etc/iptables/rules.v4.bak && sudo truncate -s 0 /etc/iptables/rules.v4
sudo rm /usr/share/polkit-1/actions/org.freedesktop.color.policy
sudo reboot
```

micro_ros_raspberrypi_pico_sdk
```
sudo apt install cmake g++ gcc-arm-none-eabi doxygen libnewlib-arm-none-eabi git python3

```