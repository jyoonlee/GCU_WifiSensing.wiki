## Motivation
![WS1](https://user-images.githubusercontent.com/57625667/119629823-58677f80-be49-11eb-98d2-efb96c7c91e6.png)

## System architecture
![WS3](https://user-images.githubusercontent.com/57625667/119637423-9ae08a80-be50-11eb-9d53-03a463aea391.png)
* Simultaneously collects CSI data and video image data from the target environment.
* Object detection is performed in the Fair MOT network using the collected image data, and a result value is derived.
* The labeling process is performed by combining the WiFi CSI data and the result value derived from the image data.
* The created dataset is trained and built into a model.

## Reference Info
* [Linux 802.11n CSI tool](https://dhalperi.github.io/linux-80211n-csitool/)
* [Linux 802.11n CSI tool supplementary](https://github.com/lubingxian/Realtime-processing-for-csitool)
* [Real time processing for CSI Tool](https://github.com/lubingxian/Realtime-processing-for-csitool)
* [Fair MOT](https://github.com/ifzhang/FairMOT)
* [BEV mapping](https://medium.com/hal24k-techblog/how-to-track-objects-in-the-real-world-with-tensorflow-sort-and-opencv-a64d9564ccb1)





## Experiment environment
* CSI extraction : Ubuntu 14.04.6 LTS  / matlab R2019a
* Fair MOT : Ubuntu 20.04.1 LTS / python 3.7.9 
* Experiment : Python 3.8.2