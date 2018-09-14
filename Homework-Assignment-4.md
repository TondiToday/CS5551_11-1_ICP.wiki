For ICP 4 we had to modify the android Translate application  in android studio to do a number of different things. 

First of all i altered the User name and Password (i did not add a screenshot but that can be found in the source code)

Then i went ahead made changes to the Translate.xml file to allow add in buttons to sign out and to add spinners dropdown menus to choose the input and output language.

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP4_ChangesToTranslateHTML.PNG]]

The corresponding JAVA can be seen below:

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP4_ChangesToTranslateJAVA.PNG]]

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP4_ChangesToTranslateJAVA2.PNG]]

The spinner choice logic is decided in the String.XML file:

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP4_ChangesToStringXML.PNG]]

This is the JAVA required to sign out:

[[https://github.com/TondiToday/CS5551_11-1_ICP/blob/master/ICP4_ChangesToSignOut.PNG]]