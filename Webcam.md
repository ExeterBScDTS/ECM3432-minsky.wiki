## mjpeg-streamer

<https://github.com/jacksonliam/mjpg-streamer>

<https://sigmdel.ca/michel/ha/rpi/streaming_en.html>

```sh
sudo mjpg_streamer -i "input_raspicam.so" -o "output_file.so -f /run -s 2 -l camera.jpg"
```

To see options use -

```sh
mjpg_streamer -i "input_raspicam.so --help"
```


## Manipulating the images

It's easy to rotate and scale images in Java, but it's quite CPU intensive for the RPi, so better to do this
on the client browser.

<https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Using_images>

## USB camera

```sh
## to specify a certain device, framerage and resolution for the input plugin:
# ./mjpg_streamer -i "input_uvc.so -d /dev/video2 -r 320x240 -f 10"
```