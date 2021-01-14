## Kóðinn
```py
from time import sleep
from picamera import PiCamera
camera = PiCamera()
camera.resolution = (1024, 768)
camera.start_preview()

#camera warm-up time
sleep(2)
camera.capture( "tst.jpg" )

```
## [Myndband](https://www.youtube.com/watch?v=IxOhOkzszCk&ab_channel=ducke3)