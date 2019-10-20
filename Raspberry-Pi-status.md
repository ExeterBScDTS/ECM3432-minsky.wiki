The TIR camera (software) is unable to cope with the Raspberry Pi "throttling" behaviour.  Running ```top``` shows the camera application jumps to 100% CPU when throttling occurs and the image will freeze.

Throttling can be detected using the Pi command ```/opt/vc/bin/vcgencmd get_throttled```

See https://github.com/raspberrypi/documentation/blob/JamesH65-patch-vcgencmd-vcdbg-docs/raspbian/applications/vcgencmd.md for details of the response code.
