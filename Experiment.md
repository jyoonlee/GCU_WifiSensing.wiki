
## CSI Extraction 


1. Run Matlab to get CSI :

        cd usr/local/MATLAB/R2019a/bin
        ./matlab


2. Upload the driver of 802.11n CSI Tool :

        sudo stop network-manager
        sudo modprobe -r iwlwifi mac80211
        sudo modprobe iwlwifi connector_log=0x1


3. To extract the CSI, enter the following command(connect Wifi) :

        iw dev
        sudo ip link show wlan0
        sudo ip link set wlan0 up
        iw wlan0 link
        sudo iw dev wlan0 connect [WiFi name]
        iw wlan0 link
        sudo dhclient wlan0


4. Extract the CSI by sending a ping :

        cd csi
        cd linux-80211n-csitool-supplementary-master/netlink
        gcc log_to_server.c -o log_to_server
        sudo ./log_to_server 127.0.0.1 8090
        

        [another terminal]
        ping -i 0.2 192.168.1.1
       
5. Experiment result :


<img src="https://user-images.githubusercontent.com/64178197/120285899-ae7c6d00-c2f8-11eb-8d1b-579966fc123c.PNG" width="600px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>

6. Extracting the CSI :  
<img src="https://user-images.githubusercontent.com/64178197/120290991-d0c4b980-c2fd-11eb-894b-0a5b5cdb529e.PNG" width="650px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>

7. Result (CSI Demo Video) :

<img src="https://user-images.githubusercontent.com/49142825/120190195-3a3bbe00-c253-11eb-98af-b8d17e16d04c.gif" width="600px" height="400px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


## Random Forest

* Run the python file

        python TrainModel.py


* The synchronization of MOT and CSI was timed. After reading the MOT and CSI results files, labels were attached at the same time.

<img src="https://user-images.githubusercontent.com/64178197/120417015-16829000-c399-11eb-9b6c-5834814eafa8.PNG" width="900px" height="150px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* At this time, there could be an error in the MOT detection, so we looked at the front and back labels and put the frequency and attached the labels. This is to increase the accuracy of synchronization. 

<img src="https://user-images.githubusercontent.com/64178197/120417369-b04a3d00-c399-11eb-8be3-1ff7b3483cd8.PNG" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* The test was conducted with Random Forest and Logistic Regression, and the measurement is accuracy.

<img src="https://user-images.githubusercontent.com/64178197/120422526-6a927200-c3a3-11eb-8a25-6c90361368ed.PNG" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* Train data 75%, validation data 25%.

<img src="https://user-images.githubusercontent.com/64178197/120425526-55b8dd00-c3a9-11eb-9080-a957c8fa6cb0.PNG" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* To improve performance, we reduced the number of columns from 90 to 6 using PCA.

<img src="https://user-images.githubusercontent.com/64178197/120425579-6ff2bb00-c3a9-11eb-8ccd-81a1f0d9734f.PNG" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* The parameters of Random Forest were tested after obtaining the optimal parameters via GridSearchCV.


<img src="https://user-images.githubusercontent.com/64178197/120425665-957fc480-c3a9-11eb-9370-18eb49e034c7.PNG" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* Logistic Regression was also tested using GridSearchCV to obtain optimal paramters.

<img src="https://user-images.githubusercontent.com/64178197/120425791-ccee7100-c3a9-11eb-9a28-2153f4268a9e.PNG" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>


* The results of testing :

<img src="https://user-images.githubusercontent.com/64178197/120425825-df68aa80-c3a9-11eb-93e9-29bf74692986.png" width="400px" height="300px" title="px(픽셀) 크기 설정" alt="RubberDuck"></img><br/>



