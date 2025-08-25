## 버전
* version_001: server - client 초기 예제


## 개요
* REST API 서버 및 클라이언트

* 서버 - Crowcpp 사용
* 클라이언트 - libcurl 사용

## 다운로드
### Crow
1. git clone https://github.com/CrowCpp/Crow.git (include에 헤더 파일 다운로드)
2. Boost 설치 
* sudo apt install libboost-all-dev
3. asio 설치 
* sudo apt install libasio-dev

### SSL 사용 
1. Self-Sign 인증서 생성
* openssl req -x509 -newkey rsa:2048 -nodes -keyout server.key -out server.crt -days 365
2. SSL 활성화
* Makefile에 다음과 같이 활성화 
* CFLAGS = -Wall -g -L$(JSONDIR) **-DCROW_ENABLE_SSL**
