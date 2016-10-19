# flyGrAM Install Guide for Windows OS

Note that this guide is targeted for Windows OS users, other OS support is extremely experimental!!

## First steps:

1. Download the latest flyGrAM software from Github (https://github.com/njmei/fly-group-activity-monitor)

2. Unzip flyGrAM zipped folder to a desired location

## Setting up the Arduino:

3. Download the free and open-source Arduino IDE (integrated development environment) (https://www.arduino.cc/en/Main/Software)

4. Plug Arduino into computer and then open the Arduino IDE software
Using the Arduino IDE open up the .ino file located in the unzipped flyGrAM software folder. The folder path should look something like: 

    > “C:\fly_gram_unzipped_location\fly-group-activitiy-monitor-master\arduino\Opto-blink_and_Solenoids\”

5. After opening up the .ino file click the “Tools” submenu and make sure that the Arduino is detected by the computer. This can be determined be looking at the “Port” and determining if “(Arduino/Genuino Uno)” immediately follows a COM port designation. Be sure to remember the COM port number! It will be used later!

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6Q2pUb0h2T3BfNVpwVlNKay1iRlVpZ0lKY0RN)

    Note: Depending on how many devices are connected to the computer, the COM port which the Arduino will be detected on could vary. Furthermore, the COM port of the arduino may also change after plugging in other devices.

6. Upload the .ino code to the Arduino by clicking the upload button. If the code compiles and upload correctly you should see the message “Done Uploading” near the bottom of the IDE screen.

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6dlVYMGFPMUNsSWk5QkJ4VlB0R0xCbE5ZSG93)

7. To further test that the upload process was successful. Open up a “Serial Monitor” instance which can be found under the “Tools” submenu.

8. In the new “Serial Monitor” window. First ensure that the baud rate is set equal to the “Serial.begin(baud_rate);” found in the Arduino code.

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6TmNwXzVDVVFnZ3U0eHh1MXNaZUR6dzZDUFQ4)

9. In the serial monitor menu type in “5,50” and then press “Enter” to start a 5 Hz 50 ms pulse width LED blink. Other frequencies and intensities of blinking can be used by typing in “desired_frequency, desired_led_on_pulse_width”. (Note: the Arduino does not check input so it is possible to enter bogus parameters like: “50,25” which will just result in the LEDs being always on)

## Setting up Python and OpenCV support:

10. Download and install Python Anaconda 2.7 64-bit (https://www.continuum.io/downloads)

11. Now open a command prompt and type: “conda update conda”. Say yes to the command prompt asking if you would like to update the conda environment.

12. Now type “conda update anaconda”. Say yes to the command prompt asking if you would like to update.

13. Finally type in “conda install pyserial” and okay the prompt asking if you would like to install the “NEW package”. You should see the following:

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6T1ZJQXo1RXlrY3RwenZlME9iTmNsT0xzWjZB)

14. Download OpenCV for windows (version 3.1) (http://opencv.org/downloads.html) 

15. Running the downloaded OpenCV file will open up an unzip location prompt. Extract the OpenCV folder to a desired location (the location doesn’t really matter. Desktop is recommended since it is easy to access)

16. In the unzipped OpenCV folder go to: \opencv\build\python\2.7\x64 (if you extracted the OpenCV folder to the desktop the path should look something like: 
> “C:\Users\user\Desktop\opencv\build\python\2.7\x64”). This folder should contain a file called “cv2.pyd”. Copy (Ctrl+C) this file.

17. Copy the “cv2.pyd” file found in \opencv\build\python\2.7\x64 to the “site-packages” folder of your Anaconda Python distribution. 
    * If you installed Anaconda Python for all users then the path to site-packages should look something like: “C:\Anaconda2\Lib\site-packages”
    * If you installed Anaconda Python only for yourself then the path to site-packages should look something like: “C:\Users\your_user_name\Anaconda2\Lib\site-packages”

## Setting up FFMPEG:

18. Download the latest ffmpeg 64-bit static for the relevant OS 

    (https://ffmpeg.org/download.html#build-linux)

    (https://ffmpeg.org/download.html#build-windows)

    (https://ffmpeg.org/download.html#build-mac)

19. Extract the downloaded compressed ffmpeg static file to the Desktop. Rename the extracted folder to “FFMPEG”. Finally, move this renamed folder to the “C:” drive. The path to the ffmpeg executable (as well as ffplay and ffprobe) should be found in “C:\FFMPEG\bin\” if the above steps have been done correctly.

## Camera calibration and testing that everything works:

20. Start up Spyder. If using Windows, make sure to start the program as an administrator! (an IDE that is included in the Anaconda Python install package and that should have already been installed)

21. Once Spyder has started up, use it to open “fly_group_activity_monitor_gui.py” located in the fly-group-activity-monitor-master folder that was downloaded and extracted. The folder path to the .py file should look something like: “\fly-group-activity-monitor-master\fly_group_activity_monitor\”

22. Once the “fly_group_activity_monitor_gui.py” file has been opened select “Python console” and make sure it is the active console. “Play” and run the file and you should see a user interface that looks like:

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6cFo2MkN2d0w4REdqWUJsZmFDSENQSmVQRm5j)

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6blE4aDduZzVXYm9MdV9odnQ1VFk2NFY4MGZF)

23. First, check that the camera is operational. To do so, click the “Preview video” button on the interface. (Note: the video window may take some time to show up. DO NOT click the “Preview video” button multiple times)
If the video that shows up is from a laptop webcam or another camera. You will need to go into your “device manager” and “disable” the camera. You can always go back and re-enable it later via the “device manager”

    Note: The preview video that is initially taken will feature some distortion (straight edges in the video will look curved). To correct for this distortion a camera calibration will need to be run.

24. Print off the 10mm checkerboard found in “\fly-group-activity-monitor\camera_calibration” and make sure to mount it on a solid flat surface. Make sure there are no wrinkles or distortions of the chessboard!

    **IMPORTANT:** Before running the camera calibration, please make sure that any infrared (IR) filter on the camera lens has been taken off and any IR back-illumination has been turned off. It is also critical that the position of the camera as well as its focus has been optimized. If the distance of the camera from the arenas or the lens focus is changed, then the calibration will need to be performed again.

25. To run the calibration, select the “calibrate camera” option in the menu of the flyGrAM user interface. Read the directions that pop up and make sure to save the resulting calibration file. (Note: If the directions are not informative enough see: https://www.youtube.com/watch?v=kizO_s-YUDU for a video example of a similar calibration process) 

    ![](https://drive.google.com/uc?id=0B3JA4Kc_6RT6T3Fpd09BV21EOTA)

    **IMPORTANT:** To get a good calibration, it is important to move the checkerboard at a slow but steady rate, taking care to rotate and translate the board so that it ends up at many different positions and angles. Calibration points will show as a rainbow colored array overlaid on the checkerboard. However, if the camera can’t detect all vertices of the checkerboard then only the previous good image will be shown. 

    Note: After collecting enough calibration points, the main “Fly Activity Assay - User Interface” window will likely show “(Not Responding)”. This is normal. Wait until the Python console shows “RMS, camera_matrix, distortion coefficients, mean error, and reprojection error” before resuming interaction with the user interface.

