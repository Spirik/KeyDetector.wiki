This is a walkthrough of an example supplied with the KeyDetector library that demonstrates use of a library to get analog signal readings.

In this example we will create sort of absolute rotary encoder using potentiometer and KeyDetector library. Rotation of the knob results in printing its current position and direction of rotation. The whole range of rotation is divided into several segments with the middle points at 25%, 50%, 75% and 100% of the range. Hence the segments: `[12.5% .. 37.5%]`, `[37.5% .. 62.5%]`, `[62.5% .. 87.5%]`, `[87.5% .. 100%]`. Once the bounds of segments are crossed the output is printed.

