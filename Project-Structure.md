# Main Process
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

# Project Structure
## Dataset
<pre>
Path: /Data
Language: .CSV
</pre>
This is a training set for drinking detection. 

This files located in this folder are automatically loaded by the API server.

Here are the rules(regular expression):
- [label, person's id] Type DateTime.csv
- label: Categorical data (3 types) (cardio exercise, drink, nothing)

    We have combined categories such as 'work out' and 'cardio exercise' into one. If you have a lot of data, you can separate it to make more granular predictions.

- person's id: This is actually a deprecated variable. I just used it to know who is data.
- type: This is the type of data. Only Health is used here.

The current number of data is 22.
Because data is clipped, the lack of datasets can be overcome.

### API Server
<pre>
Path: /Test Project/API Server
Language: PHP
</pre>
이것은 사용자 정보를 보관하고 API 요청시 데이터를 전달하기 위해 작동되는 PHP 서버이다.
세부 정보는 API Server 란 참조

### SmartWatch Application
<pre>
Path: /Test Project/Provider(Tizen)_Consumer(Android)
Language: Javascript, HTML, CSS
</pre>
이는 사용자의 스마트워치를 기반으로 timestamp, heartrate, gyroscope, gyroscope_rotation, light
5개의 값을 읽어들여 블루투스로 연결된 스마트폰으로 전송하는 역할을 수행하는 어플리케이션이다.
세부 정보는 SmartWatch 란 참조

### Data Analysis Server
<pre>
Path: /Test Project/Python Server
Language: Python
</pre>
이는 실제 사용자 정보를 처리하고 저장하는 Server와 분리되어, 요청이 들어왔을 때 사용자 데이터에 대해 음주 운전 여부를 판단하는 별도 서버이다. 따라서 API Server는 간단한 입출력, 저장 작업만 수행하고 무거운 프로세스는 Python Server로 분리되어 작동한다.

### Web Application
<pre>
Path: /Test Project/Web Application
Language: Angular8 (Javascript, HTML, CSS)
</pre>
이것은 Angular8을 기반으로 작성된 WEB 인터페이스이다. 이를 통해 사용자는 데이터를 전송하고, 다양한 그래프를 통해 결과를 확인할 수 있다.

### Data Analysis (optional)
<pre>
Path: /Test Project/Python Analysis
Language: Python
</pre>
이것은 Python 데이터 분석 작업을 수행할 때, 데이터 분포 및 모델 테스트를 쉽게 진행할 수 있도록 jupyter 를 기반으로 작성된 노트 파일이다. 실제 서비스에서는 사용되지 않는다.