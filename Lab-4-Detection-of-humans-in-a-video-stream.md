#Welcome to the RTBDA_5543 wiki!

09/20/2016

In this lab exercise, we developed an application that is capable of tracking humans in the given video stream.

In the main program (ProcessingPanel.java) we created a Detector object to store the identified human frames. We used the _fullbody_ template from the already available `BuiltInCascade `class of `HarrCascadeDetector`. Later we generated the rectangles for the human region. These rectangles were added to each frame and displayed in the output video in green color.

The input video consists of people in different poses and the application will scan through each frame of the video and highlights the identified humans with a green color bordered rectangle. Sample test output panopto video link is below:

[Human Detection - Panopto Video](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ccbffc2c-94fb-49a5-a66e-c858aaa98453)

##Sample Output Screenshots:

![Human Detection](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab4/ObjectTracking/output/Screenshots/HT1.PNG)

![Human Detection](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab4/ObjectTracking/output/Screenshots/HT2.PNG)

![Human Detection](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab4/ObjectTracking/output/Screenshots/HT3.PNG)