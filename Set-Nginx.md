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
