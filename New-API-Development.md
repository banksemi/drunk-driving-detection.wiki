# API 개발 순서
API는 /Project/API Server/api/ 폴더에 저장됩니다. 따라서 새로운 API를 만들기 위해서는 해당 폴더 내에 php 파일을 추가하기만 하면 됩니다.

### 기본 요소
먼저 아래의 문장을 추가하세요. 이것은 API에 필요한 여러 모듈을 불러오는 역할을 수행합니다.
```
include_once("../index.php");
```

그 다음 API의 권한을 지정해야합니다.
```
APILevel::Need(APILevel::student);
```
비 로그인 상태에서 사용 가능한 API를 만들고 싶다면 <code>APILevel::**student**</code> 대신 <code>APILevel::**guest**</code>를 사용할 수 있습니다.


### API 결과 반환

이제 해당 PHP 파일 코드가 종료 될 때 서버는 자동으로 <code>**$resultMessage**</code> 에 있는 정보를 JSON 형식으로 반환합니다.
따라서 <code>**$resultMessage**</code> 에 결과를 저장하는 코드가 필요합니다.


# 예시 코드

## 유저 정보를 반환하는 API
### 기본 정보
- 해당 API는 로그인 상태에서 수행될 수 있습니다.
- 해당 API는 유저의 정보를 읽은 후 반환합니다.

```
<?
    include_once("../index.php");
    APILevel::Need(APILevel::student);
    
    $user = UserInfo::GetInstance();
    $resultMessage->id = $user->id;
    $resultMessage->branch_name = $user->branch_name;
    $resultMessage->name = $user->name;
    
?>
```