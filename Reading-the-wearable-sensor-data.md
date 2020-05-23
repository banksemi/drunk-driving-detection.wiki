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
![Screenshot_2019-10-03-22-29-22](https://user-images.githubusercontent.com/17453822/66256761-244ecf00-e7cc-11e9-9d9f-119715d6cf36.png)