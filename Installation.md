## Minimum requirements
- **Hardware**
    - Android-based smartphone
    - Tizen-based smart watch
    - Beacon

- **Software**
    - IDE
        - Android Studio >= 3.0
        - Tizen Studio
        - Visual code (Angular 8)
    - Back-end software
        - Apache 2.4
        - PHP 7.0
        - MariaDB 10

## Testing devices (verified)
- Android Smartphone: Galaxy S5 & Galaxy Note 9
- Tizen smartwatch: Samsung Galaxy watch, Samsung Gear S3
- iBeacon

## IDE for development (verified)
- Android Studio 4.0 (193.6911.18.40.6514233, built on May 21, 2020) (SDK 29)
- Tizen Studio
- Visual code (Angular 8)

# Server Setting
## Install packages
Install Apache 2.4, PHP 7.0, MariaDB 10, Python 3.5


## Setup API Server
### Setup Database
Create a database to store user data using SQL File.
Now we will start the API server to handle user requests.

### Setup Virtual hosts (web)
First, we will separate the API server and the front-end server through Apache's virtual host.

Open <code>/conf/httpd.conf</code>

Uncomment to load the virtual host confing file.

<pre>
# Virtual hosts
Include conf/extra/httpd-vhosts.conf
</pre>

We will add an API server and a front-end server.

Now, <code>Open conf/extra/httpd-vhosts.conf</code>

If you don't own a domain, use a port-based virtual host.

```
<VirtualHost *:80>
    DocumentRoot /var/www/omeka-A
</VirtualHost>
<VirtualHost *:8081>
    DocumentRoot /var/www/omeka-B`
</VirtualHost>
```

가상 호스트 설정
httpd.conf 
아파치 설치 디렉토리

/Project/API Server/ㅁㄱ
/Project/API Server 폴더를 가

/Project/API Server 폴더를 Apache 2.4를 통해 가상 호스트로 등록하세요.




이 프로젝트는 크게 3개의 큰 프로젝트를 작동시켜야한다.
3가지는 웹 서버(API+UI), 안드로이드(웹서버와 스마트워치 연결), 스마트워치(데이터 수집)이다.

# 웹 서버 세팅
여기에는 유저를 위한 프론트엔드 서버와 API 처리를 위한 백엔드 서버로 나뉜다.
nginx 혹은 apache를 이용하여 웹서버를 가동시켜야한다.

또한 프론트엔드 서버와 백엔드 서버를 분리시켜야한다.
여기에는 크게 3가지 방법이 있다.
1. 폴더명을 통해 프론트/백엔드 구분
    - API 서버: https://example.com/api
    - 프론트엔드 서버: https://eaxmple.com/frontend

1. 도커를 이용하여 포트번호를 통해 프론트/백엔드 구분
    - API 서버: https://example.com/api
    - 프론트엔드 서버: https://eaxmple.com/frontend
또한 포트번호 or 폴더명 or 도메인을 이용하여 프론트엔드 접근 URL과 API URL을 생성해야한다.


# 스마트폰 어플리케이션 빌드
1. 안드로이드 스튜디오에서
Project/Provider(Tizen)_Consumer(Android)/Consumer 오픈

2. 해당 프로젝트는 Android SDK Build-Tools 29를 이용함.
따라서 빌드가 원활히 되지 않을 때에는
Tools - SDK Manager - SDK Tools Tab을 클릭한다.
![image](https://user-images.githubusercontent.com/17453822/83287417-991fbf00-a21c-11ea-837a-bbcec95d0ba5.png)
아래에 Show Package Details를 누르고 Android SDK Build-Tools 29.0.0를 설치하면 된다.

3. 빌드 후 실행 테스트
