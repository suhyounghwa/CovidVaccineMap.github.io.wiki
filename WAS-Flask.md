## 파이썬 가상환경(venv : Virtual Environments) 구성  

파이썬, PIP 설치 후 파이썬의 가상환경인 venv의 구성을 위한 디렉토리 생성  
여기서는 /flask_dir 라는 경로 생성  
`sudo mkdir /flask_dir`  
![image](https://user-images.githubusercontent.com/87630630/129863421-244ced9b-0b54-4d6b-854c-8a2d9881cf0f.png)  
소유자를 module2, 그룹을 module2로 생성 -> 주로 작업할 계정이 module2  
다른 계정으로 파이썬으로 작성한 웹서버를 구동하고 싶으면 해당 계정과 계정이 속한 그룹 지정  
`sudo chown module2:module2 /flask_dir`  
![image](https://user-images.githubusercontent.com/87630630/129863489-f65e7e05-2919-400b-b97a-11124329df5d.png)  
![image](https://user-images.githubusercontent.com/87630630/129863530-8eebc976-0711-41db-b26e-551860690772.png)  
flask_dir 디렉토리로 이동 후 Python3의 가상환경인 venv 패키지 설치  
`cd /flask_dir`  
`sudo apt-get install python3-venv`  
![image](https://user-images.githubusercontent.com/87630630/129863575-2d473b00-c866-4f98-92da-e94b8d1abf98.png)  
설치 후 가상환경 구성을 위해 생성해둔 /flask_dir 디렉토리에서 새로운 가상환경 만들어줌  
가상환경의 이름 : www_3.0  
`python3 –m venv www_3.0`  
![image](https://user-images.githubusercontent.com/87630630/129863639-928879b6-1636-41c3-98cc-dd672efefd55.png)  
이 venv의 가상환경은 도커처럼 가상환경으로 들어가거나 나올 수 있음  
이때, bin 디렉토리의 active 스크립트를 이용해 진입/나올 수 있음  
단, 도커처럼 호스트의 디렉토리나 파일과 가상환경의 디렉토리와 파일들이 완전히 격리되지는 않음  
생성된 가상환경에 들어가보면 여러 개의 디렉토리와 파일이 생성되어 있는 것 확인  
`cd www_3.0`  
![image](https://user-images.githubusercontent.com/87630630/129864251-3caeaa24-ee1a-4d59-ac89-3b00822cfb4f.png)  
가상환경으로 진입하기 위해 bin 디렉토리의 activate 명령어 이용  
`cd bin`  
![image](https://user-images.githubusercontent.com/87630630/129864302-5934d789-bcd3-4423-b0ff-2add1dfdfc27.png)  
activate파일은 스크립트 -> 실행퍼미션(x)이 부여되어 있지 않음 -> source 명령을 이용해 실행  
`source activate`  
위의 activate 스크립트를 실행 후 프롬프트가 바뀌는 것 확인가능  
가상환경 명칭이 ( )에 포함되어 명령프롬프트의 맨 앞에 표시 : (www_3.0)  
www_3.0 이라는 가상환경으로 진입했다는 것 확인  

## 파이썬 프레임워크 Flask 설치  
Flask라는 파이썬 웹 프레임워크 설치  
`pip install Flask`, `pip3 install Flask`  
![image](https://user-images.githubusercontent.com/87630630/129864519-2fe28c01-463c-447c-af82-b5aeaf132da7.png)  
정상적으로 설치되었다면 “파이썬 + 파이썬 가상환경 + 웹서버” 설치까지 완료된 것  

## 파이썬 웹페이지 작성 및 실행  
웹프레임워크(Flask)까지 설치 완료 후 홈페이지 소스를 작성할 디렉토리 생성  
여기선 /www_3.0 이라는 디렉토리 생성  
`cd flask_dir`  
`sudo mkdir /www_3.0`  
생성한 디렉토리의 소유자를 웹서버를 실행할 계정의 소유자로 변경  
여기서는 module2 계정과 module2 그룹으로 지정  
`sudo chown module2:module2 /www_3.0`  
![image](https://user-images.githubusercontent.com/87630630/129864579-06eb472e-2af3-4f13-8fbc-9165d779445b.png)  
소스파일은 app.py라는 이름으로 생성 후 아래 내용 작성  
`cd www_3.0`  
`vi app.py`  
```
from flask import Flask  
app = Flask(__name__)  

@app.route(‘/hello’)  
def hello_index():  
	return ‘Hello, World!’
@app.route('/test')
def test():
        return 'test'
```  

![image](https://user-images.githubusercontent.com/87630630/129864640-0edcee2f-5e13-41f9-a0f8-602a0ec9cce2.png)  
위 파일(app.py)은 Flask 웹프레임워크로 작성하는 메인 앱이 될 것  
이 Flask 애플리케이션 이름을 환경변수로 지정, 디버깅 모드를 위한 환경변수도 지정해줌  
`FLASK_APP=app`  
`export FLASK_APP`  
`FLASK_ENV=development`  
`export FLASK_ENV`  
![image](https://user-images.githubusercontent.com/87630630/129864708-288c86a3-e065-4835-aaa1-f8d2b63f806a.png)  
환경변수가 정상적으로 설정되어있는지 확인  
`env | grep FLASK`  
![image](https://user-images.githubusercontent.com/87630630/129864761-415d2a09-a156-4ac3-a44d-613e00960915.png)  
환경변수까지 확인 되었으면 flask 명령어로 다음과 같이 웹 애플리케이션 실행  
`flask run --host=’0.0.0.0’ --port=3000’  
![image](https://user-images.githubusercontent.com/87630630/129864820-628bba1e-d1a6-4b8d-a7ae-9ac00999e811.png)  
Flask 명령에 애플리케이션 명을 주지 않으면 환경변수 FLASK_APP에 지정된 애플리케이션을 찾음  
-> app이라는 애플리케이션을 찾는데 그 파일명은 .py를 붙여 app.py를 찾아 실행하는 것  
만약 --host=0.0.0.0을 주지 않으면 기본적으로 127.0.0.1의 IP로 들어오는 요청만 처리함  
이 경우 다른 컴퓨터(PC)의 브라우저에서 리눅스 http://서버IP:3000과 같이 호출해도 Flask 웹서버는 응답하지 않음  
-> 반드시 서버의 IP 또는 0.0.0.0의 IP를 host 변수에 지정해주어야 함  
![image](https://user-images.githubusercontent.com/87630630/129864921-e1d65255-71d7-4d49-84b1-027b15c7a17a.png)  
호출이 정상적으로 처리되면 flask 명령어로 실행한 창에 디버깅에 도움이 되는 로그 출력됨  
![image](https://user-images.githubusercontent.com/87630630/129864962-8f52f413-81c9-4ee0-aa3c-9917d495ecb0.png)  
매번 가상환경을 Activate하고 웹어플리케이션 관련 환경변수를 설정한 뒤 프로젝트의 소스파일이 있는 경로로 이동하는 것은 번거로움 -> 이 과정을 하나의 쉘스크립트에 저장, 한번에 실행  
다음과 같이 쉘스크립트를 만들고 다음부터는 쉘 스크립트를 실행해 한번에 가상환경에 진입  
Flask 명령으로 웹서버를 구동하는 라인 포함해도 좋음  
![image](https://user-images.githubusercontent.com/87630630/129865080-16be4ea0-91de-4152-bf71-44ad24972859.png)  
![image](https://user-images.githubusercontent.com/87630630/129865118-f187dbd9-fcf3-443d-9488-aa3753c4fece.png)  
## 또다른 실행방법  
Flask 명령어로 app 웹애플리케이션을 실행하면 내부적으로 python명령을 이용해 실행하게 되지만 직접 python 명령으로 app.py를 실행할 수도 있음  
-> app.py 소스에 app.run()함수를 추가로 작성해줌  
```
if __name__ == ‘__main__’:  
	App.run(host:’0.0.0.0’, port=3000)
```  

![image](https://user-images.githubusercontent.com/87630630/129865202-a8816c64-9706-42a4-8aae-627acfcdffe3.png)  
app.run() 함수에 host와 post를 위와 같이 인자로 전달해주어야 함  
이후 python3 명령으로 app 웹애플리케이션 실행  
![image](https://user-images.githubusercontent.com/87630630/129865263-91137e33-b01e-4a88-8eb9-5f2cfd562a96.png)
