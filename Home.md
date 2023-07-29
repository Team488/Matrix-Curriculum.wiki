# FRC488 - Computer Vision (Mock) Curriculum

## Beginner: Python
If you are new to programming or new to the Python language and want to learn it, a great resource would be [Automate The Boring Stuff With Python](https://automatetheboringstuff.com/) and [Python MOOC by University of Helsinki](https://programming-23.mooc.fi/).

However, if you are transitioning from Core Programming or have pre-existing knowledge of programming languages such as Java and want to learn Python without consulting any new tutorials or code, you can consider learning as you go by thinking in Java syntax/concepts and translate it into Python through googling how to do certain things the Python way. Programming concepts stays the same no matter which language you are using; the main differences of languages are syntaxes and the levels of abstractions.

For example, you can try searching: 
- `How to write a Python array`
- `What is String.toString() in Python`
- `How to convert a string to an integer in Python`

I would recommend checking out the [Python Documentation Tutorials](https://docs.python.org/3/tutorial/) and the [Documentation](https://docs.python.org/3/index.html) itself.

In terms of using Python for Computer Vision processing, we usually use it for prototyping our ideas since Python is extremely easy to use for programming and prototyping ideas whereas C++ requires a lot of error handling and complicated syntaxes.

Finally, we rewrite our Python code into C++ as the speed of Python is much slower than C++. 

---
## Experimental Curriculum:
1. Introduction to Images
   - Pixels, Image Manipulation, Color Space
   - Grayscale, RGB, HSL, HSV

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
    - Checkerboard
    - Camera Matrix
6. Object Detection
    - Histogram, Morphology.. etc

XBOT Internal Tools:
1. [MainReactor](https://github.com/Team488/MainReactor)


---
## Resource Dump: CV Curriculums:
Here are a list of Computer Vision curriculums/resources that are found online:
[IV Labs](https://github.com/IvLabs/resources)

... TBA

---


## Intermediate: C++ ##
C++ is generally much more complicated than Python but it offers the speed and performance that beats Python and is also considered one of the fastest programming languages as it is [statically typed](https://www.baeldung.com/cs/statically-vs-dynamically-typed-languages#:~:text=Statically%20Typed%20Languages&text=This%20means%20that%20before%20source,Go%2C%20Pascal%2C%20and%20Swift.) versus Python's [dynamically typed](https://www.baeldung.com/cs/statically-vs-dynamically-typed-languages#:~:text=4.%20Dynamically%20Typed%20Languages) language.
. Speed is especially important for applications of Computer Vision 


---
