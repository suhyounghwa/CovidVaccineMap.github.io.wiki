### ⦁ WEB Server 세팅 확인

1. 데이터 전송  
HTML 텍스트 파일을 비롯하여 이미지나 음성 데이터 같은 정적인 컨텐츠를 웹 클라이언트에 전송  
-> 클라이언트 사이드 랜더링(React, Vue, Angular 등)에 의해 생성된 빌드 파일(정적 파일) 제공 가능

2. 어플리케이션 실행  
웹서버 내에 PHP 와 같은 모듈을 내장, 웹 서버가 직접 Application Server 실행  
-> 이미지 압축 등의 기능을 사용 가능  

3. 프록시 처리  
클라이언트의 요청을 Application Server로 전달하는 역할  
-> 캐시 처리, 로드 밸런싱 기능, 암호화 기능 등 처리 가능  
-> 웹 서버가 사용되는 가장 큰 이유 중 하나  

### ⦁ NIC 설정 확인

### ⦁ 프록시 설정 및 동작 여부 확인

### ⦁ WAS Server 세팅 확인

### ⦁ NIC 설정 확인

### ⦁ Network 연결 상태 확인

netstat - 네트워크 접속, 라우팅 테이블, 네트워크 인터페이스의 통계 정보를 보여주는 도구  
사용 방법 : netstat [옵션] [| grep 포트 번호 or 서비스 명]  

option :  
-l (listen) : 연결 가능한 상태  
-n (number port) : 포트 넘버  
-t (tcp) : tcp  
-u (udp) : udp  
-p : 프로그램 이름 / PID  
-a : 모두  
-i : 이더넷 카드별 정상/에러/드랍 송수신 패킷 수 확인  
-r : 라우팅 테이블  
-s : 네트워크 통계  

자주 사용 하는 옵션  
netstat -nap : 연결을 기다리는 목록과 프로그램을 보여줌  
netstat -an | grep 포트번호 : 특정 포트가 사용 중에 있는지 확인  
netstat -nlpt : TCP listening 상태의 포트와 프로그램을 보여줌  

netstat 상태 값

![캡처](https://user-images.githubusercontent.com/87630630/129681900-c9425274-e97f-45fd-a39c-a4a633342746.PNG)