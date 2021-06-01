실험 방법, 추출 동영상, 학습 알고리즘
## CSI Extraction 
**- 먼저 CSI를 받아오기 위한 Matlab을 실행시킵니다. 그 후 802.11n CSI Tool의 Driver를 Upload해줍니다.**

1. Run Matlab to get CSI :

        cd usr/local/MATLAB/R2019a/bin
        ./matlab


2. Upload the driver of 802.11n CSI Tool :

        sudo modprobe -r iwlwifi mac80211
        sudo modprobe iwlwifi connector_log=0x1


3. To extract the CSI, enter the following command :

        sudo stop network-manager
        iw dev
        sudo ip link show wlan0
        sudo ip link set wlan0 up
        sudo ip link show wlan0
        iw wlan0 link
        sudo iw dev wlan0 connect OpenWrt
        iw wlan0 link
        sudo dhclient wlan0


4. Extract the CSI by sending a ping of the desired speed :

        cd csi
        cd linux-80211n-csitool-supplementary-master/netlink
        gcc log_to_server.c -o log_to_server
        sudo ./log_to_server 127.0.0.1 8090
        
        [another cmd]
        ping -i 0.2 192.168.1.1
        

git clone https://github.com/jyoonlee/GCU_WifiSensing.git
<img src="https://user-images.githubusercontent.com/64178197/119650662-0a5d7680-be5f-11eb-853e-757f96b654dd.PNG" width="550px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>





**- CSI를 추출하기 위해 다음과 같은 명령어를 작성합니다.**

<img src="https://user-images.githubusercontent.com/64178197/119651214-bacb7a80-be5f-11eb-899b-0427e3bd6f83.PNG" width="450px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>




**- 원하는 속도의 ping을 보내어 CSI를 추출합니다.**

<img src="https://user-images.githubusercontent.com/64178197/119651570-1dbd1180-be60-11eb-8b11-5a6baea47bfb.PNG" width="750px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>



**- CSI 추출 화면은 다음과 같습니다.**

<img src="https://user-images.githubusercontent.com/64178197/119652104-a9cf3900-be60-11eb-89df-57f4f3ce265a.PNG" width="350px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>

**- CSI 추출 화면은 다음과 같습니다.**

<img src="https://user-images.githubusercontent.com/64178197/119652761-78a33880-be61-11eb-96f2-9af1347f0106.PNG" width="550px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>

