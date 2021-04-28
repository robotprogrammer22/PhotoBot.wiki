## Set Up
* Follow the instructions at https://sdk.sphero.com/docs/getting_started/raspberry_pi/raspberry_pi_setup/  to set up the Raspberry Pi for robot use.
* To connect your device to the Raspberry Pi through bluetooth, install blueman on the Raspberry Pi
* * Sometimes the default bluetooth interface doesn't want to connect to devices. Using this package worked for my Android device.
* To run the livestream, run the following command. Replace "RTMP_STREAM_LINK_HERE" with the RTMP stream link for your choice of streaming platform. You will need a stream key in order to connect to the streaming service.
`raspivid -t 0 -fps 25 -hf -b 2000000 -o - | ffmpeg -i - -vcodec copy -an -r 30 -g 30 -bufsize 2000000 -pix_fmt yuv420p -f flv RTMP_STREAM_LINK_HERE`
* * For Twitch, the stream link should be in the format: `rtmp://live.twitch.tv/app/STREAM_KEY_HERE`

