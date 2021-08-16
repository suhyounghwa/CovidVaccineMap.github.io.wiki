#### VMs Name
> module2-WAS.vhdx
#### VMs Location
> C:\HyperV\VMs\
#### Generation
> 2 Generation
#### Network Setting
> In-NIC
#### Image File
> ubuntu-20.04.2-live-server-amd64.iso 
#### OS
> Ubuntu 20.04
#### API
> Python 3.8
#### CPU
> 2
#### Memory
> 4GB
#### Hard Disk
> 30GB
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