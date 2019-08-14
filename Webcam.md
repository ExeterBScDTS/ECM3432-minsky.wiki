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

See also <https://www.w3schools.com/css/tryit.asp?filename=trycss3_transform_rotate>

## USB camera

```sh
sudo mjpg_streamer -i "input_uvc.so -n -f 5 -r 1024x576 -d /dev/video0"  -o "output_file.so -f /run -s 10 -l camera.jpg"
```

