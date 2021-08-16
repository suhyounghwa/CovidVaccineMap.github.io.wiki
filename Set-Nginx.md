## 프록시 설정
> /etc/nginx/conf.d/proxy.conf
```
server {
  # 80번 포트로 nginx가 요청을 수신
  listen 80;
  listen [::]:80;

  # / 경로로 요청이 들어왔을 때 (하위 경로로 들어왔을 때도 포함)
  location / {
    # proxy_pass (실제 http 서버가 열려있는 url); 으로 프록시 설정이 끝난다.
    proxy_pass http://127.0.0.1:3000; 
  }
}
```
## NIC 설정
vEthernet(In-NIC) -> 인터넷 프로토콜 버전4(TCP/IPv4)  
> IP : 10.0.0.254  
> Subnet Mask : 255.255.255.0  
  
vEthernet(Default Switch) -> 인터넷 프로토콜 버전 4(TCP/IPv4)  
> IP : 172.18.32.1  
> Subnet Mask : 255.255.240.0  
  
vEthernet(WSL) -> 인터넷 프로토콜 버전 4(TCP/IPv4)  
> IP : 172.22.80.1  
> Subnet Mask : 255.255.240.0  
  
Wi-Fi 속성 공유  
> 홈 네트워킹 연결 : vEthernet(In-NIC)
  
ubuntu20.04 설정  
> 네트워크 어댑터 가상 스위치 In-NIC 사용
## 보안부팅
> 사용안함
## 검사점
> 사용안함