# Table of Contents #
1. Authentication
   1. [Login](#login)
   1. [Logout](#logout)
2. Get Base Information
   1. [Get Server Information](#Get-Server-Information)
   1. [Get User Information](#Get-User-Information)
3. Analysis
   1. [Analysis](#Analysis)


## Login ##

UUID 기반 로그인이 아닌 아이디와 패스워드를 바탕으로 로그인을 시도할 때 사용합니다.

Name: `Login.php`

**Parameters:**

Parameter   | Type     | Description
------------|----------|------------
`id`    | string   | 접속하려는 계정 ID
`password`    | string   | password

Example:

```http
POST /Login.php?id=banksemi&password=p123
```

**Returns:**

JSON 'success' code               | Scenario
----------------------------------|---------------------
0                                 | 아이디가 없거나 패스워드가 다름
1                                 | 로그인 성공


## Logout ##

현재 연결된 세션을 로그아웃 처리합니다.

Name: `Logout.php`

Example:

```http
/Logout.php
```

**Returns:**

JSON 'success' code               | Scenario
----------------------------------|---------------------
0                                 | 아이디가 없거나 패스워드가 다름
1                                 | 로그인 성공


## Get Server Information ##

서버의 도메인, 이름, 간단한 설명을 취득합니다.

Name: `GetServerInfo.php`

Example:

```http
/GetServerInfo.php
```

**Returns:**

Property       | Type          | Description
---------------|---------------|-------------
`server_info/site_name`              | string        | 사이트 이름
`server_info/footer_message`         | string        | 사이트 하단에 들어갈 설명
`server_info/api_uri`                | string        | API 요청을 위한 베이스 주소


## Get User Information ##

로그인된 세션에 대해 ID, 닉네임을 취득합니다.

Name: `GetUserInfo.php`

Example:

```http
/GetUserInfo.php
```

**Returns:**

Property       | Type          | Description
---------------|---------------|-------------
`id`           | string        | 접속된 ID or 스마트폰의 UUID
`name`         | string        | 닉네임 or 스마트폰의 UUID


## Analysis ##

데이터를 업로드받아 음주 여부를 확인하고 결과를 반환합니다. 이 프로세스는 아래의 단계를 수행하게 됩니다.
1. 클라이언트는 HTTP 스트림을 통해 수집된 기록을 csv 형태로 전달
2. 서버는 해당 정보를 수신한 후 `/upload/Y-m-d H-i-s.csv`에 저장됩니다.
3. 해당 php 코드에 Fixed 되어 있는 서버 정보를 활용하여 파이썬 서버에 소켓으로 연결
4. 파이썬 서버에 업로드된 csv 파일을 접근할 수 있는 고유 주소 전달
5. 파이썬 서버는 해당 주소를 기반으로 HTTP를 통해 csv 파일 다운로드 및 데이터 분석 수행
6. 결과를 소켓통신으로 PHP 서버에 반환
7. PHP 서버는 해당 정보를 클라이언트에 반환하면서 데이터베이스에 저장.

Name: `Test.php`

Example:

```http
/Test.php
```

**Parameters:**

Parameter   | Type     | Description
------------|----------|------------
`application_name`    | string   | 해당 데이터를 분석한 뒤 저장할 프로필 아이디
`type`    | string   | 데이터 타입 (`health` 만 사용 가능)

**Returns:**

Property       | Type          | Description
---------------|---------------|-------------
`result`       | string        | 현재 어떤 상태인지 반환 (일반, 음주, 운동)
