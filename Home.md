# FRC488 - Computer Vision (Mock) Curriculum

## Beginner: Python
If you are new to programming or new to the Python language and want to learn it, a great resource would be [Automate The Boring Stuff With Python](https://automatetheboringstuff.com/) and [Python MOOC by University of Helsinki](https://programming-23.mooc.fi/).

However, if you are transitioning from Core Programming or have pre-existing knowledge of programming languages such as Java and want to learn Python without consulting any new tutorials or code, you can consider learning as you go by thinking in Java syntax/concepts and translate it into Python through googling how to do certain things the Python way. Programming concepts stays the same no matter which language you are using; the main differences of languages are syntaxes and the levels of abstractions.

For example, you can try searching: 
- `How to write a Python array`
- `What is String.toString() in Python`
- `How to convert a string to an integer in Python`

I would recommend checking out the [Python Documentation Tutorials](https://docs.python.org/3/tutorial/) and the [Documentation](https://docs.python.org/3/index.html) itself if you want to try jumping straight into the Pythonic world.

In terms of using Python for Computer Vision processing, we usually use it for prototyping our ideas since Python is extremely easy to write programming and prototyping ideas whereas C++ requires a lot of error handling and complicated syntaxes.

Finally, we will usually rewrite our Python code into C++ as the speed of Python is much slower than C++. 

---
## Experimental Curriculum:
TODO: Add code to the repository of example code such as image manipulations, using apriltags, camera calibrations.. etc. and add links to the resources or write our own tutorial.

1. Introduction to Images
   - Pixels, Image Manipulation, Color Space
   - Grayscale, RGB, HSL, HSV

2. Introduction to Cameras
    - Lens (Regular, Fisheye)
    - Pinhole Cameras
    - What cameras do the team use?

2. OpenCV Basics
   - Loading, displaying and saving images
   - Capturing video from camera frames
   - Annotating mats: drawing shapes, text
   - Image operations: pixels, properties (shape, data type), resizing
   - Bitwise operations
   - Changing ColorSpace

3. Computer Vision Basics
    - Transformations
    - Kernels and Convolution

4. AprilTags (and PhotonVision?)
   - What is an AprilTag? Families? ID?
   - Detecting [Python AprilTags](https://pypi.org/project/apriltag/) 

5. Camera Calibration
    - Checkerboard ([Python Example (488-2019)](https://github.com/Team488/MainReactor/tree/master/calibration/RegularCameraCalibration))
    - Camera Matrix

6. Object Detection ([Python Example (488-2023)](https://github.com/Team488/mrc/blob/johnny/histogram_streaming/histogram_streaming.py)
    - Histogram, Morphology.. etc

Other CV Topics:
1. Getting an object's depth and angle from center of the camera
2. Robot arm kinematics

XBOT Internal Tools:
1. [MainReactor](https://github.com/Team488/MainReactor)
2. [MRC Histogram Creation GUI tool](https://github.com/Team488/mrc/blob/main/histogram_gui.py)


FRC Topics:
1. [NetworkTables](https://docs.wpilib.org/en/stable/docs/software/networktables/networktables-intro.html)
---
## Resource Dump: CV Curriculums:
Here are a list of Computer Vision curriculums/resources that are found online (but yet to be verified):

- [IV Labs](https://github.com/IvLabs/resources)
- [Udacity: Introduction to Computer Vision CS6476](https://www.udacity.com/course/introduction-to-computer-vision--ud810)
- [First Principles of Computer Vision](https://www.youtube.com/@firstprinciplesofcomputerv3258/playlists)
- [The Ancient Secrets of Computer Vision (UW CSE455)](https://www.youtube.com/watch?v=8jXIAWg_yHU&list=PLjMXczUzEYcHvw5YYSU92WrY8IwhTuq7p)
- TBA.

---


## Intermediate: C++ ##
C++ is generally much more complicated than Python but it offers the speed and performance that beats Python and is also considered one of the fastest programming languages as it is [statically typed](https://www.baeldung.com/cs/statically-vs-dynamically-typed-languages#:~:text=Statically%20Typed%20Languages&text=This%20means%20that%20before%20source,Go%2C%20Pascal%2C%20and%20Swift.) versus Python's [dynamically typed](https://www.baeldung.com/cs/statically-vs-dynamically-typed-languages#:~:text=4.%20Dynamically%20Typed%20Languages) language.

Speed is especially important for applications of Computer Vision since cameras will usually capture at framerates starting from 20 frames per second up to 400+ frames. It would be optimal for our code to process the data as fast as the cameras can process it.

If you want to learn C++ from the ground up, [learncpp](https://www.learncpp.com/) is the best place for covering both beginner and advanced C++ topics and that follows modern and best practice guidelines.

[C++ Reference Page](https://en.cppreference.com/w/)


---
