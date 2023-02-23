# WIFI 자동 연결
```bash
sudo cat /etc/wpa_supplicant/wpa_supplicant.conf

wpa_passphrase 와이파이이름 '비밀번호'

 -> 위 명령어 입력 시 아래 처럼 출력됨
network={
   ssid="와이파이이름"
   #psk="비밀번호"
   psk = ~~~
}
network={
   ssid="와이파이이름"
   #psk="비밀번호"
   psk=53d92a34f43d2dcda92866d8d99f70b895dd6bc247831a5310deea525d47eab1
}
 -> 위의 내용을 복사해서 wpa_supplicant.conf에 붙여넣기

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
sudo reboot
```

# IP 고정 할당

```bash
sudo nano /etc/dhcpcd.conf

interface wlan0
static ip_address=172.16.1.~
static routers=172.16.255.255
static netmask=255.255.0.0

sudo wpa_cli -i wlan0 reconfigure
```