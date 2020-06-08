# Architecture
This page describes the overall structure of the project.
![image](https://user-images.githubusercontent.com/17453822/84065809-e90e3b00-a9ff-11ea-91a5-c96fdfd58ec6.png)

## Main Process

1. We recognize biometric data through smart watches.

1. This information is sent to the smartphone.

1. The smartphone sends this data to the server through the API and server determined whether or not to drink.

1. If it is determined to be drinking, the alcohol detection schedule starts.
    - If alcohol detection schedule was started
        1. It uses the beacon placed in the driver's seat to locate the user.
        1. If it is determined that the user has been seated in the driver's seat, an alert process is initiated.
        1. At this time, we can use multiple beacons to improve driver seat determination accuracy.




If you know what works in more detail, Go to [Project-Structure page](https://github.com/banksemi/drunk-driving-detection/wiki/Project-Structure)