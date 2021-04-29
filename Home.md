## Set Up
* Follow the instructions at https://sdk.sphero.com/docs/getting_started/raspberry_pi/raspberry_pi_setup/  to set up the Raspberry Pi for robot use.
* To connect your device to the Raspberry Pi through bluetooth, install blueman on the Raspberry Pi
    * Sometimes the default bluetooth interface doesn't want to connect to devices. Using this package worked for my Android device.
* To run the livestream, run the following command. Replace "RTMP_STREAM_LINK_HERE" with the RTMP stream link for your choice of streaming platform. You will need a stream key in order to connect to the streaming service.
`raspivid -t 0 -fps 25 -hf -b 2000000 -o - | ffmpeg -i - -vcodec copy -an -r 30 -g 30 -bufsize 2000000 -pix_fmt yuv420p -f flv RTMP_STREAM_LINK_HERE`
* * For Twitch, the stream link should be in the format: `rtmp://live.twitch.tv/app/STREAM_KEY_HERE`

### Installing packages
* When installing packages, in most cases sudo apt-get install package_name works. To make sure this project works, you will need to install blueman or another bluetooth package, as well as ffmpeg or avconv depending on your version of Raspberry Pi software.


## Resources Used
These resources were used as guides to write code or as research when figuring out how to develop code.
* https://www.hackster.io/tinkernut/raspberry-pi-twitch-o-matic-190a15
* https://www.raspberrypi.org/forums/viewtopic.php?t=49530
* https://www.raspberrypi.org/forums/viewtopic.php?t=212417
* https://www.businessinsider.com/how-to-find-twitch-stream-key
* https://www.twitch.tv/creatorcamp/en/setting-up-your-stream/broadcast-recommendations/
* https://developer.android.com/training/game-controllers/controller-input
* https://www.makeuseof.com/tag/how-to-connect-a-game-controller-to-android-for-console-like-gameplay-si/
* https://developer.android.com/guide/topics/ui/declaring-layout
* https://www.raspberrypi.org/forums/viewtopic.php?t=198415
* https://www.raspberrypi.org/forums/viewtopic.php?p=947185#p947185
* https://stackoverflow.com/questions/22899475/android-sample-bluetooth-code-to-send-a-simple-string-via-bluetooth
* https://stackoverflow.com/questions/45140098/how-to-send-receive-messages-via-bluetooth-android-studio
* https://developer.android.com/guide/topics/connectivity/bluetooth.html
* https://developer.android.com/guide/topics/connectivity/bluetooth-le#find
* https://docs.python.org/3/library/threading.html
* https://stackoverflow.com/questions/43535997/execute-a-function-periodically-in-python-for-every-n-milliseconds-in-python-2
* https://docs.python.org/3/library/time.html
* https://sdk.sphero.com/docs/samples_content/raspberry_pi/python/keyboard_control_sample/
* https://sdk.sphero.com/docs/faqs/rvr_faq/
* https://developer.android.com/studio/debug
* https://developer.android.com/studio/profile/android-profiler















