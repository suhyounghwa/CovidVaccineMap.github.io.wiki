* reverse-proxy를 위한 conf 파일 생성  
`sudo vi /etc/nginx/conf.d/reverse-proxy.conf`
> reverse-proxy.conf
```
server {
  # 80번 포트로 nginx가 요청을 수신
  listen 80;
  listen [::]:80;

  # index.html 경로 수정  
  root html;
  index index.html index.htm;

  # / 경로로 요청이 들어왔을 때 (하위 경로로 들어왔을 때도 포함)
  location /test {
    # proxy_pass (실제 http 서버가 열려있는 url); 으로 프록시 설정이 끝난다.
    proxy_pass http://10.0.0.26:5000; 
  }
  location /hello {
    proxy_pass http://10.0.0.26:5000; 
  }
}
```
* ngix 설정 변경  
/etc/nginx/sites-enabled 안에 있는 파일이 아닌 위에 생성한 /etc/nginx/conf.d/reverse-proxy.conf 로 동작할 수 있도록 수정  
`sudo vi /etc/nginx/nginx.conf`    
![image](https://user-images.githubusercontent.com/43572462/130181288-1756281a-3778-43bd-aa40-eb8cb7e04b27.png)
* index.html 수정  
`sudo vi /usr/share/nginx/html/index.html`  
![image](https://user-images.githubusercontent.com/43572462/130181781-b79f55f4-68b3-4d17-90bc-9ea4fa4481ae.png)
* nginx 리로딩  
`sudo service nginx reload`  
* 접속 확인  
![image](https://user-images.githubusercontent.com/43572462/130181436-3e792080-3b11-4a61-9497-d63475d0b34c.png)
* 10.0.0.16/hello  
![image](https://user-images.githubusercontent.com/43572462/130181547-36731744-f93d-47c9-a9b6-1de8bf869850.png)
* 10.0.0.16/test  
![image](https://user-images.githubusercontent.com/43572462/130181621-553ef6c8-1fd1-4d8e-9f3d-cbe85993faac.png)