## Window NIC 설정
vEthernet(In-NIC) -> 인터넷 프로토콜 버전4(TCP/IPv4)  
> IP : 10.0.0.254  
> Subnet Mask : 255.255.255.0  
    
Wi-Fi 속성 공유  
> 홈 네트워킹 연결 : vEthernet(In-NIC)
  
ubuntu20.04 설정  
> 네트워크 어댑터 가상 스위치 In-NIC 사용

## Ubuntu20.04 NIC 설정
Edit eth0 IPv4 configuration
> IPv4 Method : Menual  
```
> Subnet : 10.0.0.0/24  
> Address : 10.0.0.16  
> Gateway : 10.0.0.254  
> Name servers : 168.126.63.1,168.126.63.2
```