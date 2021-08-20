* Ubuntu20.04 설정
* Python3.8 설치 후 defalt 설정
* virtualenv 모듈을 설치  
`sudo apt install python3-venv`
* 디렉토리 생성  
`mkdir myapp`  
`cd myapp`
* 가상환경 설치  
`python3 -m venv venv`
* 가상환경 활성화  
`source venv/bin/activate`
* Flask 설치  
`pip install Flask`
* 파이썬 파일 작성  
`vi app.py`  
* app.py  
```
from flask import Flask

app = Flask(__name__)

@app.route('/')
def root():
   return 'Hello World!'
@app.route('/hello')
def hello():
   return 'hello'
@app.route('/test')
def test():
   return 'test'

if __name__ == '__main__':
   app.run(host='0.0.0.0', port=5000) 
``` 
* Run  
`python3 app.py`
* 가상환경 비활성화  
`deactivate`