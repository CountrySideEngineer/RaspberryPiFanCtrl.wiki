## About
This is a project to present python codes to control fan on raspberry pi (RaspberryPi3 model B).

### Detail
This is a collection of python codes to get CPU temperature, judge the mode whether to activate fan or not, and activate fan on raspberry pi by the judge.
To use this codes, connect fan line to GPIO pin on raspberry pi and copy all codes of this project, and edit GPIOFan.py of line 10 to change the GPIO number.
In default, it is set 2.
And then, run code below:
<pre>
python3 fan_control.py
</pre>
After this command, the monitoring, recording, and controlling fan will start!