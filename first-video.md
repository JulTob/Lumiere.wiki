## Our first video: color noise
First we prepare the environment, if you have experience with Python programming this will sound very familiar. We are going to use virtualenv to isolate our environment. If you don’t have it, you can easily install it
```python
pip install virtualenv
```
Then we create the environment and install the dependencies
```python
virtualenv env --python=python3.6
source env/bin/activate
pip install numpy
pip install opencv-python
```
To demonstrate everything works fine and we can actually create our first video, it will contain 10 seconds of color noise. 


We start with the imports, we only need numpy and two imports from OpenCV, we will come back to those:


```python
import cv2
import numpy as np
from cv2 import VideoWriter, VideoWriter_fourcc

```
Then we initialize variables that we will use to configure the video, self explanatory:

```python
width = 1280
height = 720
FPS = 24
seconds = 10
```
To save a video file, OpenCV needs two things: a codec VideoWriter_fourcc and a writer object VideoWriter . FourCC is a 4-byte code used to specify the video codec, you can find a list of available codes here.

```python
fourcc = VideoWriter_fourcc(*'MP42')
video = VideoWriter('./noise.avi', fourcc, float(FPS), (width, height))

```
Note the video writer takes four parameters:
Path of the video (usually .avi, .mov or .mp4, depending on the codec).
FourCC codec
Frames per seconds
Size: a tuple (width, height).
The we create a loop to write to the video frame by frame. In OpenCV we can represent an image (a frame, in this case) with a three-dimensional numpy array of uint8 type. The dimensions of the array are height , width (note the order is reversed) and the number 3 , one fore each channel (reed, green and blue). Using np.random.randint we initialize each position with a value between 0 and 225. Finally we add each frame to the video using video.write :

```python
for _ in range(FPS*seconds):
   frame = np.random.randint(0, 256,
                             (height, width, 3),
                             dtype=np.uint8)
   video.write(frame)

```
After finishing the loop we call release to tell the writer we are done with the video:
```python
video.release()

```
That’s all! That is everything we needed to create or first video. The content is not very impressive, but still… This is the full code for the first video:

```python
import numpy as np
from cv2 import VideoWriter, VideoWriter_fourcc

width = 1280
height = 720
FPS = 24
seconds = 10

fourcc = VideoWriter_fourcc(*'MP42')
video = VideoWriter('./noise.avi', fourcc, float(FPS), (width, height))

for _ in range(FPS*seconds):
    frame = np.random.randint(0, 256, 
                              (height, width, 3), 
                              dtype=np.uint8)
    video.write(frame)
video.release()

```
## Adding some movement
Now we will build on top of the previous code to create our second (and last of this tutorial) video. This time we will add some movement on top the this boring noise. We’ll add a moving black circle that will go from left to right of the screen. First we define a couple of new variables that we’ll use to paint the circle:

```python
radius = 150
paint_y = int(height/2) # will be painted in the middle

```
Now, the loop will be a little different, we’ll use the counter i to position the X coordinate of the circle (Y is constant, defined by paint_y ). It will go from -radius to radius+width with a step of 6, so it is not so slow.

```python
for paint_x in range(-radius, width+radius, 6):

```
The frame will be initialized exactly the same as before, but a line after that we’ll paint our little black circle ⚫.

```python
   cv2.circle(frame, (paint_x, paint_h), radius, (0, 0, 0), -1)

```

That will be all the changes necessary. After that we write the frame every iteration of the loop (exactly as before) and finally we release the video to flush all the information into it.
This is the full code






```python
import cv2
import numpy as np
from cv2 import VideoWriter, VideoWriter_fourcc

width = 1280
height = 720
FPS = 24
seconds = 10
radius = 150
paint_h = int(height/2)

fourcc = VideoWriter_fourcc(*'MP42')
video = VideoWriter('./circle_noise.avi', fourcc, float(FPS), (width, height))

for paint_x in range(-radius, width+radius, 6):
    frame = np.random.randint(0, 256, 
                              (height, width, 3), 
                              dtype=np.uint8)
    cv2.circle(frame, (paint_x, paint_h), radius, (0, 0, 0), -1)
    video.write(frame)

video.release()


```

Conclusion
We learned the very basic steps to start creating videos with few lines of Python using OpenCV.
Of course the utility of writing video programmatically goes beyond writing random things and moving circles. For instance each frame could come from stored images using cv.imread or it may from from a camera using cv2.VideoCapture. For each frame we can perform one or many different operations before adding to the video, like color conversions, find contours, morphological transformations, etc.





