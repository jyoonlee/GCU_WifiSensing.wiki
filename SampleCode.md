## System architecture
![WS3](https://user-images.githubusercontent.com/57625667/119637423-9ae08a80-be50-11eb-9d53-03a463aea391.png)
* Simultaneously collects CSI data and video image data from the target environment.
* Object detection is performed in the Fair MOT network using the collected image data, and a result value is derived.
* The labeling process is performed by combining the WiFi CSI data and the result value derived from the image data.
* The created dataset is trained and built into a model.


## 1. CSI data extraction

## 2. Multiple object detection

## 3. Labeling & Training