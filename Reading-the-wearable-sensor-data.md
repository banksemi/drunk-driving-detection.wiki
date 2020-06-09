Tizen smartwatches and smartphones connect via SASocket.
In this project, smartwatch is the host. Therefore, the smart watch automatically tries to connect to the smartphone.

# Used Sensor
The data collected is as follows:
* Heart Rate: Once every 60 seconds, measured for 30 seconds.
* Gyroscope Sensor: Similar to acceleration
* Gyroscope Rotation Vector Sensor: smartwatch angle
* Light Sensor: smartwatch light

The data sent to the smartphone to String (JSON) format.
<pre>
{
   'heartRate':'64',
   'light': 234,
   'motion':{
      'gyroscope':{
         'x':0,
         'y':0,
         'z':0
      },
      'gyroscopeRotation':{
         'x':0,
         'y':0,
         'z':0
      }
   }
}
</pre>

# Data Analysis
We classify this data using machine learning.
However, before using machine learning, we checked the distribution and characteristics of the data.
