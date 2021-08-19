## Python 가상 환경 만들기  
모듈 python3-venv을 설치할 패키지를 설치하여 시작  
`sudo apt install python3-venv`  
Flask 프로젝트의 상위 디렉터리 생성  
`mkidr myproject`  
생성 후 디렉터리로 이동  
`cd myproject`  
Flask 프로젝트의 Python 요구 사항을 저장할 가상 환경 만듦  
`python3 -m venv myprojectenv`  
Python의 로컬 복사본이 프로젝트 디렉터리 내에서 pip 호출 myprojectenv되는 디렉터리에 설치됨  
가상 환경에 응용프로그램을 설치하기 전에 활성화  
`source myprojectenv/bin/activate`  

## Flask 애플리케이션 설정  
이제 가상환경에 있으므로 Flask 및 uWSGI 설치 후 애플리케이션 설계 가능  
휠 아카이브가 없는 경우에도 패키지가 설치되도록 하려면 wheel의 로컬 인스턴스와 함께 설치 pip함  
`pip install wheel`  
참고 : 사용중인 python 버전에 관계 없이 가상 환경이 활성화되면 pip명령 사용해야함(pip3말고)  
이제 Flask와 uWSGI 설치  
`pip install uwsgi flask`  

### 샘플 앱 만들기  
이제 flask 사용이 가능하므로 샘플 애플리케이션을 만들어 볼 것  
`vi myprojsect/myproject.py`  
```
from flask import Flask  
app = Flask(__name__)  

@app.route("/")  
def hello():  
    return "<h1 style='color:blue'>Hello There!</h1>"  

if __name__ == "__main__":  
    app.run(host='0.0.0.0')  
```  
ufw 방화벽 활성화 / 애플리케이션 테스트를 위해 포트에 대한 액세스 허용  
`sudo ufw allow 5000`  
Flask 앱 테스트  
`python myproject.py`  
프로덕션 환경에서 이 서버 설정을 사용하지 않도록 알려주는 유용한 경고를 포함하여 다음과 같은 출력이 표시  
```
Output 
* Serving Flask app "myproject" (lazy loading)  
 * Environment: production  
   WARNING: Do not use the development server in a production environment.  
   Use a production WSGI server instead.  
 * Debug mode: off  
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
```  
웹 브라우저에서 서버IP주소로 방문  
![image](https://user-images.githubusercontent.com/87630630/130041949-68ee0ee3-79ab-4a74-84fb-76b684c8c618.png)  
### WSGI 진입점 생성  
애플리케이션의 진입점 역할을 할 파일 생성 -> uWSGI 서버와 상호 작용하는 방법을 알려줌  
`vi myproject/wsgi.py`  
```
from myproject import app  
  
if __name__ == "__main__:  
    app.run()
```  
## uWSGI 구성