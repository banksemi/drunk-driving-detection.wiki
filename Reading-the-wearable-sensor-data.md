Tizen smartwatches and smartphones connect via SASocket.
In this project, smartwatch is the host.


The process of sending and receiving data is as follows:
1. Send a 'Connect' request from your smartphone to smartwatch.
2. The data collection application runs automatically on the smartwatch.
3. The data is displayed on your smartphone in real time.

The data collected is as follows:
* Heart Rate: Once every 60 seconds, measured for 30 seconds.
* Gyroscope Sensor: Similar to acceleration
* Gyroscope Rotation Vector Sensor: smartwatch angle


The data sent to the smartphone is in String (JSON) format.
<pre>
{
   'heartRate':'64',
   'motion':{
      'Gyroscope':{
         'x':0,
         'y':0,
         'z':0
      },
      'GyroscopeRotation':{
         'x':0,
         'y':0,
         'z':0
      }
   }
}
</pre>
