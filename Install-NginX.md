`sudo apt update`    
![1](https://user-images.githubusercontent.com/87630630/129536125-e89157f6-b191-4320-9653-9ce152c312e8.png)  
`sudo apt upgrade`  
![2](https://user-images.githubusercontent.com/87630630/129536316-e70d9efd-27cd-4ebc-bfab-e30a47322892.png)  
`sudo apt install -y nginx`  
nginx 설치  
![3](https://user-images.githubusercontent.com/87630630/129536665-14b55b7f-7ad8-4e8d-b468-fd119b9c9279.png)  
`sudo service nginx start`   
nginx 시작   
`sudo service nginx status`, `systemctl status nginx service`  
nginx 상태 확인  
![4](https://user-images.githubusercontent.com/87630630/129536842-9996fd05-e281-420c-a3f4-9ce2c82499ac.png)  
`sudo nginx -v`  
nginx 버전 확인  
![5](https://user-images.githubusercontent.com/87630630/129536870-0905e7df-29e6-41ea-a6a7-847a06d431fd.png)  
`sudo find / -name nginx.conf`  
nginx가 설치된 경로 찾기  
![6](https://user-images.githubusercontent.com/87630630/129536961-d89abb14-0dc7-4b95-a736-15ab347dc805.png)  
`netstat -lntp`  
80번 포트가 리스닝중이면 실행된 상태  
![7](https://user-images.githubusercontent.com/87630630/129537094-1ff5dead-fac1-4271-8089-706264a3b119.png)  
해당 IP주소(10.0.0.16)로 접속  
![8](https://user-images.githubusercontent.com/87630630/129537353-52e35ff5-6e11-4af7-958e-8dba58cdc9d9.png)  
nginx 정상 접속 확인  
![9](https://user-images.githubusercontent.com/87630630/129537412-13c91019-7f3a-44ec-a8b2-8a32ecc1a490.png)
