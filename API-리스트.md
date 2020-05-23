
1. [Authentication]
   1. [Login](#login)
   1. [Logout](#logout)
2. [Get Base Information]
   1. [Get Server Information](#Get-Server-Information)
   1. [Get User Information](#Get-User-Information)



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
