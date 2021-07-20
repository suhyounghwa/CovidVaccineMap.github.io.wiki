# DataCleaning.py 코드 리뷰
## GetCenterData(resultData, address, name, number) : 데이터 정제 함수
### 변수 설명 
'''
    백신접종 센터 데이터 정제 함수 (주소/센터명/전화번호 추출)
    resultData - 백신접종 센터 JSON 데이터
    address - JSON 파일의 주소 변수 명
    name - JSON 파일의 센터명 변수 명
    number - JSON 파일의 전화번호 변수 명
    Main에서의 함수 호출 예 
         DataCleaning.GetCenterData(resultData, "orgZipaddr", "orgnm", "orgTlno")
'''
