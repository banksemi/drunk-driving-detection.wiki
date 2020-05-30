필수 하드웨어
- 안드로이드 기반 스마트폰
- 타이젠 기반 스마트워치
- 비콘 장치

테스트 하드웨어
- 갤럭시 S5 & 갤럭시 노트 9
- 타이젠 기반 스마트워치
- i비콘

테스트 IDE
- 안드로이드 스튜디오 4.0 (193.6911.18.40.6514233, built on May 21, 2020) (SDK 29)
- 타이젠 스튜디오
- 비주얼 코드 (Angular 8)

이 프로젝트는 크게 3개의 큰 프로젝트를 작동시켜야한다.
3가지는 웹 서버(API+UI), 안드로이드(웹서버와 스마트워치 연결), 스마트워치(데이터 수집)이다.

# 웹 서버 세팅



# 스마트폰 어플리케이션 빌드
1. 안드로이드 스튜디오에서
Project/Provider(Tizen)_Consumer(Android)/Consumer 오픈

2. 해당 프로젝트는 Android SDK Build-Tools 29를 이용함.
따라서 빌드가 원활히 되지 않을 때에는
Tools - SDK Manager - SDK Tools Tab을 클릭한다.
![image](https://user-images.githubusercontent.com/17453822/83287417-991fbf00-a21c-11ea-837a-bbcec95d0ba5.png)
아래에 Show Package Details를 누르고 Android SDK Build-Tools 29.0.0를 설치하면 된다.

3. 빌드 후 실행 테스트
