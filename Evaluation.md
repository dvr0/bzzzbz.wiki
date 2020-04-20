This section reports the procedures and the results of the evaluation of the **bzzzbz** system, in terms of:
- Real-time audio responsiveness: Measuring the latency between the audio routed to the pi and the rendered screen coming from the pi facilitates the assesment of the real-time capabilites of the synth. It also enables the quantitative evaluation of the software performance shining light on possible bottlenecks. (When programming complex shaders the GPU usage increases slowing down the render)
- Stability: It is important that the output renders at a stable FPS and the shader implementation does not change the desired quiality of the video. To assess this the timestamp at each render has to be recorded and the resultant FPS can be calculated.

To evaluate these criteria an oscilloscope was used and the LatencyTest class was utilized that builds on the gpio-sysfs repository made by Bernd Porr. This allows for low-level communication with the GPIO pins on the pi, hence this method introduces negligable latency, however the serial bus can also be used.

# Real time response
From the assessment grid: "Assessment of latencies in the application context"

# Stabilty