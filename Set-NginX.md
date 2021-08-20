* default virtual host 설정  
`unlink /etc/nginx/sites-enabled/default`
* reverse-proxy를 위한 conf 파일 생성  
`sudo vi /etc/nginx/sites-available/reverse-proxy.conf`
> reverse-proxy.conf
```
server {
  # 80번 포트로 nginx가 요청을 수신
  listen 80;
  listen [::]:80;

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
* nginx 리로딩  
`sudo service nginx reload` 
* 적용되었는지 확인  
 `curl http://10.0.0.26:5000`
> curl 후, Permission Denied 등 이상한 오류가 뜨면 안 된다. 만약 오류가 뜬다면 vi /etc/nginx/nginx.conf 의 user nginx 부분을 root로 바꾼다.
* sites-enabled에 추가  
`ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/reverse-proxy.conf`
* 적용 검사  
`nginx -t`
* index.html 경로 수정  
`sudo vi /etc/nginx/sites-enabled/default`  
> 만약 sites-enabled에 default 파일이 없다면 sites-available 안에 있는 defalut 파일로 수정 후 아래 명령 수행  
> `sudo mv /etc/nginx/sites-available/defalut /etc/nginx/sites-enabled`  

![4](https://user-images.githubusercontent.com/74041144/130018671-0fb0afdf-12f8-4416-8c73-5ed8cdee480a.png)
* index.html 수정  
`sudo vi /usr/share/nginx/html/index.html`  
![index](https://user-images.githubusercontent.com/43572462/130027346-928676aa-4d81-44d3-b477-1393875681d7.png)
* nginx 리로딩  
`sudo service nginx reload`  
* 접속 확인  
![image](https://user-images.githubusercontent.com/43572462/130033146-738338a3-d116-41c3-97c5-705fd1a3d0d2.png)