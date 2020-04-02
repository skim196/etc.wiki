## 집계구 
### 집계구 설정기준
인구(기본요인) : 최적 500명. 최소 300명
동질성요인 : 주택유형, 평균지가
집계구 형상 : 형태, 크기

###집계구 경계기준
기초단위구 : 읍면동별로 가구수에 상관없이 도로,하천,철도,산능성 등과 같은 준항구적인 명확한 지형지물을 이용하여 구획한 최소 단위구역

※ 2006년도 국가GIS 지원연구(GIS기반 소지역 통계집계 공표구역의 획정 및 관리방안 연구) 참조

### 집계구코드(13자리)
읍면동코드(7)+대구역번호(2)+집계구일련번호(2)+집계구분할번호(2)

### 특성
주된 구획요인이 인구수이므로 아파트 단지 등이 여러 구역으로 분할되기도 함
통계청 읍면동 경계를 따름
 

## 행정구역 영어로

|제목|영어|제목|영어|
|------|---|---|----|
|서울특별시|Seoul Metropolitan City|서울특별시장 |Seoul Metropolitan City Mayor|
|광역시	|Metropolitan City |광역시장 |Metropolitan City Mayor|
|도	|Do	|도지사	|Do governor|
|자치도	|Self-Governing Province |자치도지사 |Self-Governing Province Governor|
|시	|Si	|시장	|head of a Si|
|자치시	|Self-Governing City |자치시장 |Self-Governing City Mayor|
|군	|Gun	|군수	|head of a Gun|
|구	|Gu	|구청장	|head of a Gu|
|읍	|Eup	|읍장	|head of a Eup|
|면	|Myeon	|면장	|head of a Myeon|
|동	|Dong	|동장	|head of a Dong|



## ref_code

* 통계지리정보서비스
* 자료신청 서비스 설명 가운데
https://sgis.kostat.go.kr/contents/shortcut/shortcut_05_02.jsp


## 전수집계구 경계

* 국가공간정보포털 오픈마켓
http://data.nsdi.go.kr/dataset/20171206ds00004


## 대한민국 행정구역 SHP

UTM-K(GRS80 타원체) 좌표계

[대한민국 최신 행정구역(SHP) 다운로드](http://www.gisdeveloper.co.kr/?p=2332)



## 좌표계

발췌:
[좌표계 코드 및 인자정리(GRS80, Bessel)](https://m.blog.naver.com/PostView.nhn?blogId=nyong291&logNo=221276982442&proxyReferer=https%3A%2F%2Fwww.google.com%2F)

1. 국토지리정보원 표준(GRS80)

  * QGIS에서 좌표를 선택할때 EPSG 코드를 보고 선택하시면 좌표에 맞게 떨어집니다.
     (우리나라는 거의 중부원점을 많이 쓰이기에 앞에 두었습니다)

* EPSG:5186
중부원점(GRS80)-falseY:60000
+proj=tmerc +lat_0=38 +lon_0=127 +k=1 +x_0=200000 +y_0=600000 +ellps=GRS80 +units=m +no_defs

* EPSG:5185
서부원점(GRS80)-falseY:60000
+proj=tmerc +lat_0=38 +lon_0=125 +k=1 +x_0=200000 +y_0=600000 +ellps=GRS80 +units=m +no_defs
* EPSG:5187
동부원점(GRS80)-falseY:60000
+proj=tmerc +lat_0=38 +lon_0=129 +k=1 +x_0=200000 +y_0=600000 +ellps=GRS80 +units=m +no_defs
* EPSG:5188
동해(울릉)원점(GRS80)-falseY:60000
+proj=tmerc +lat_0=38 +lon_0=131 +k=1 +x_0=200000 +y_0=600000 +ellps=GRS80 +units=m +no_defs


2. 지리원 표준(BESSEL)
* EPSG:5174
보정된 중부원점(Bessel): KLIS에서 중부지역에 사용중
+proj=tmerc +lat_0=38 +lon_0=127.0028902777778 +k=1 +x_0=200000 +y_0=500000 +ellps=bessel +units=m +no_defs +towgs84=-115.80,474.99,674.11,1.16,-2.31,-1.63,6.43

* EPSG:5173
보정된 서부원점(Bessel): KLIS에서 서부지역에 사용중
+proj=tmerc +lat_0=38 +lon_0=125.0028902777778 +k=1 +x_0=200000 +y_0=500000 +ellps=bessel +units=m +no_defs +towgs84=-115.80,474.99,674.11,1.16,-2.31,-1.63,6.43

* EPSG:5176
보정된 동부원점(Bessel): KLIS에서 동부지역에 사용중
+proj=tmerc +lat_0=38 +lon_0=129.0028902777778 +k=1 +x_0=200000 +y_0=500000 +ellps=bessel +units=m +no_defs +towgs84=-115.80,474.99,674.11,1.16,-2.31,-1.63,6.43

* EPSG:5175
보정된 제주원점(Bessel): KLIS에서 제주지역에 사용중
+proj=tmerc +lat_0=38 +lon_0=127.0028902777778 +k=1 +x_0=200000 +y_0=550000 +ellps=bessel +units=m +no_defs +towgs84=-115.80,474.99,674.11,1.16,-2.31,-1.63,6.43

* EPSG:5177
보정된 동해(울릉)원점(Bessel): KLIS에서 울릉지역에 사용중
+proj=tmerc +lat_0=38 +lon_0=131.0028902777778 +k=1 +x_0=200000 +y_0=500000 +ellps=bessel +units=m +no_defs +towgs84=-115.80,474.99,674.11,1.16,-2.31,-1.63,6.43


## 추가 좌표

1. 좌표계가 입력되지 않은 파일이란건 님이 올리신 shp 파일중 prj 파일이 존재 하지 않기 때문입니다...





2. 5179로 지정 하는건   쉽게 말해서 때려 맞추는 거죠 ^^

   하는 방법은 일반자료실에 있는 183번 글

8. 기타 자료 좌표계가 정의되지 않은 파일의 좌표계 확인 과정과 On the fly 투영

이 글을 읽어 보시면 많은 도움이 될꺼애용 ^^



쉽게 생각 하시면 되용  우리 나라에서 사용 하는 좌표계는 몇개 안됩니다

원점차이 - 서부 중부 동부 세계로 나뉜다고 보심 되구용 보통 좌표계에 west  central east 로 나누워져 있다고 보심 되요 요근래는 거즘 다 중부원점으로만 사용 됩니다 ^^



지적도 - BESSEL 좌표계 (구좌표계) - 도쿄, 동경 좌표계 (예전에 쓰던 좌표계)

          - Korean_1985_Modified_Korea_Central_Belt
            WKID: 5174 Authority: EPSG

수치지형도 - GRS80 (신) : 요즘 측량및 도면은 거의 이좌표계 입니다

               - Korea_2000_Korea_Central_Belt_2010
                 WKID: 5186 Authority: EPSG

               -GRS80(구) : 예전좌표구요  북위 10만 차이 입니다..

               -Korea_2000_Korea_Central_Belt
                WKID: 5181 Authority: EPSG


이 두 좌표계만 알아도 우리 나라 공공기관 및 모든 지도 및 측량 자료 공간정보 자료는 이 두좌표계로만 만들어 진다고 보시면 됩니다.. ^^


지도의 경우는
다음 지도의 경우, EPSG  5181 일명,  Korea_2000_Korea_Central_Belt 좌표계를
네이버의 경우, EPSG   5179  Korea_2000_Korea_Unified_Coordinate_System
VWorld의 경우, EPSG  3857  WGS_1984_Web_Mercator_Auxiliary_Sphere 좌표계를 사용합니다.