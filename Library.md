This page explains **how the libraries are used in this project**.
![WS6](https://user-images.githubusercontent.com/57625667/120338235-01711700-c32f-11eb-92d5-12514e8b48e2.png)
In our project, **Fair MOT** and **Linux 802.11n CSI tool** library were used. Each library was used when recognizing and tracking objects from the video data received from the initial camera and when collecting and quantifying Wi-Fi CSI data from the AP.


## Fair MOT
![WS7](https://user-images.githubusercontent.com/57625667/120342198-86a9fb00-c332-11eb-9312-bdf4f0940055.png)

**Fair MOT** is a high-performance library for multi-object tracking research. In this project, it was used to track the number and location of people in an indoor space. The above picture is a picture of human object recognition in a video taken on the **1st floor of Gachon University IT building**. As you can see in the picture, each person is marked with a bounding box, and you can see how many people there are and where they are in the space where they were filmed.


### Result(example)
![WS10](https://user-images.githubusercontent.com/57625667/120345722-b1e21980-c335-11eb-864c-409724bcb3fc.png)

As for the learning result, the ID of the recognized object and coordinates on the frame where the object is located are output for each frame. We aggregated this information to create a label for the environment in which the CSI was collected.


## Linux 802.11n CSI Tool
![WS8](https://user-images.githubusercontent.com/57625667/120342886-2c5d6a00-c333-11eb-85b1-5feb319921da.png)

**Linux 802.11n CSI Tool** is a library for collecting Wi-Fi CSI data in a Linux environment, and it was used when extracting CSI data in this project. The picture above shows the CSI received by three receiving antennas as a graph, and each color means an antenna. The collected CSI signal consists of a total of 90 channels.

### Result(example)
![WS11](https://user-images.githubusercontent.com/57625667/120347209-0a65e680-c337-11eb-8a16-3eb77d444855.png)

The extracted result is like the picture above. Information on a total of 90 channels is collected, and we formed data with 91 columns by **adding the time information at which each CSI was extracted**. The CSI data collected in this way is labeled with the results obtained from the vision data and used for learning.


