This section reports the procedures and the results of the evaluation of the **bzzzbz** system, in terms of:
- Stability: It is important that the output renders at a stable FPS and the shader implementation does not change the desired quiality of the video. To assess this the timestamp at each render has to be recorded and the resultant FPS can be calculated.
- Real-time audio responsiveness: Measuring the latency between the audio routed to the pi and the rendered screen coming from the pi facilitates the assesment of the real-time capabilites of the synth. It also enables the quantitative evaluation of the software performance shining light on possible bottlenecks. (When programming complex shaders the GPU usage increases slowing down the render)


To evaluate these criteria an oscilloscope was used and the LatencyTest class was utilized that builds on the gpio-sysfs repository made by Bernd Porr. This allows for low-level communication with the GPIO pins on the pi, hence this method introduces negligable latency, however the serial bus can also be used to test the performance with some modification to the code.

# Stabilty

To gain an insight into the rendering speed a GPIO test pin was set up to change state after the buffers were swapped in the main.cpp by the GLUT library (glutSwapBuffers() function). Measuring the frequency of the signal on the oscilloscope reveales the FPS as the square wave indicated by the blue signal has a frequency matching the FPS as each cycle consists of two frames and two renders. It can be seen on the figure below that an average 30 FPS was measured.
![](https://github.com/daviderovell0/bzzzbz/blob/release_1.0/media/frequencytestofbzzzbz.jpg)

# Real time response

![](https://github.com/daviderovell0/bzzzbz/blob/release_1.0/media/latencytestbzzzbz.jpg)
