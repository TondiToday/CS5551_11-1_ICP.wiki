I could not complete homework assignment 5, as i was not able to figure out why code was not able to run. I managed to get the location marker to show up but it would always center at the Google Headquarters as opposed to my current location. I modified MyMapsActivity.java accordingly and updated the gradle scripts.

I altered onCreate, onMapReady and onLocationChanged to update a the Maps with the current location and marker as seen in the below images.

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP5_Image1.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP5_Image2.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP5_Image3.PNG]]

And i also imported the following libraries

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP5_Image4.PNG]]

However every time i ran the application and opened the Maps section, it would just open an empty version of Google Maps with no location marker and no origin. As seen below, or open with a location marker at the Google Headquarters (as seen in the video):

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP5_Image5.PNG]]

There where no errors within the "Logcat" or "Run" which indicated anything and the only way to troubleshoot would have been to start from the beginning. Which was not possible due to time constraints.



