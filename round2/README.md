# 교내 도로·인도 현장 대조

게임 기준은 원본 main `f20294a`와 이번 PR `f6ea0c1`이다. 각 쌍에서 좌표·시선·화각을 고정했다.

중간점이 교내에 있는 차도 선형 179개와 별도 인도 선형 81개를 길이 150m 이하로 나누고, 지상 횡단보도 선형 74개를 더했다. 총 414개 구간이며 차도에 붙어 별도로 지도화되지 않은 보도는 해당 차도 화면에 포함했다. 길 위 또는 조사 지점 25m 안에서 본 378개, 25~52m 떨어진 접근 시점에서 본 31개를 실제 거리뷰와 대조했다.

[차도](survey/road.md) · [인도](survey/sidewalk.md) · [지상 횡단보도](survey/crossing.md) · [카메라 좌표와 출처](survey/cameras.json)

대표 이미지의 거리뷰 기준은 도로의 월드 좌표와 진행 방향이다. 학교 지도 사진과 핸드헬드 사진은 현관·연석·굴곡·주차열의 상대 위치로 카메라를 추정했다. 촬영 날짜, 차량과 식생, 유동 인구, 게임 건물 모델에 따라 시야가 달라질 수 있다. 조사표의 자료가 없는 곳은 빈칸으로 표시했다.

## 대표 비교와 사진 출처

### 58동 경영대학 북측 보도

분홍색과 회색 블록 띠, 도로 가장자리 황색 빗금과 주황색 분리봉을 대조했다.

[수정 전](examples/g8/before.webp) · [수정 후](examples/g8/after.webp) · [실제 원본](https://www.mapillary.com/app/?pKey=177494748220531&focus=photo) · [거리뷰](https://map.kakao.com/?panoid=1213023961&pan=194.01663208007812&tilt=6&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=489499.0&urlY=1101836.0)

filipb · 2022-12-02 · Mapillary · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · 원본 비율을 유지한 WebP 변환.

### 223동 우석경제관 앞 버스 정차 구간

정류장 파란 테두리와 면, 진입부 적색 포장, 황색 중앙선, 정류장 지나 횡단보도 남쪽의 노란색·흰색 과속방지턱.

[수정 전](examples/wooseok-bus-stop/before.webp) · [수정 후](examples/wooseok-bus-stop/after.webp) · [실제 원본](https://www.mapillary.com/app/?pKey=1674595319628601&focus=photo) · [거리뷰](https://map.kakao.com/?panoid=1213023884&pan=113.7&tilt=-15.33&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=490072.0&urlY=1101759.0)

2023-06-24 · West9876 (Mapillary) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · 원본 비율을 유지한 WebP 변환.

### 103동 규장각 전시실 앞 진입마당

차도 경계에서 전시실 쪽까지 석재 마당을 연결하고 중앙에 잘못 생긴 가로수를 제외했다. 목재 화분 4개와 꽃을 배치했다.

[수정 전](examples/kyujanggak-forecourt/before.webp) · [수정 후](examples/kyujanggak-forecourt/after.webp) · [실제 원본](https://map.snu.ac.kr/web/facility_detail.action?lat_val=37.46226&lon_val=126.95028&convinType=Y&inst_seq=115)

서울대학교 캠퍼스맵 공식 사진 · 촬영일 미공개.

### 130·133동 남측 산책보도와 주차 가장자리

직선부의 서향 장면. 북쪽 보도 너머로 낮아지는 식재대, 남쪽의 주차, 중앙선과 마름모 예고 표시, 서쪽 끝의 교차로를 이용해 대조했다.

[수정 전](examples/133-west/before.webp) · [수정 후](examples/133-west/after.webp) · [실제 원본](https://www.mapillary.com/app/?pKey=273335214527279&focus=photo) · [거리뷰](https://map.kakao.com/?panoid=1212892048&pan=278&tilt=6&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=489221.0&urlY=1098460.0)

2017-04-11 · thebigtouffe · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · 원본 비율을 유지한 WebP 변환.

### 40동 남동측·나들문 G6 서쪽 굽은길

굽은 도로의 북서향 장면. 북쪽 보도 아래 운동장 철망, 남쪽 수림과 주차, 노란 가장자리와 작은 규제봉의 순서를 이용해 대조했다.

[수정 전](examples/40-bend/before.webp) · [수정 후](examples/40-bend/after.webp) · [실제 원본](https://www.mapillary.com/app/?pKey=136127198440031&focus=photo) · [거리뷰](https://map.kakao.com/?panoid=1212892054&pan=313&tilt=6&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=489362.0&urlY=1098417.0)

2017-04-11 · thebigtouffe · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · 원본 비율을 유지한 WebP 변환.

### 310동 엔지니어하우스 승하차 진입부

중앙 유리 지붕과 주출입구, 그 앞의 긴 식재섬을 기준으로 동쪽에서 서쪽을 보았다. 학교 사진의 촬영일과 카메라 위치는 제공되지 않는다.

[수정 전](examples/310-front/before.webp) · [수정 후](examples/310-front/after.webp) · [실제 원본](https://map.snu.ac.kr/api/upload/default/F_BUILD_0000181.jpg) · [거리뷰](https://map.kakao.com/?panoid=1212902582&pan=121.4&tilt=9.5&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=489228.0&urlY=1096975.0)

서울대학교 캠퍼스맵 공식 사진 · 촬영일 미공개.

### 920동 방범센터 진입로

주차면 옆 아스팔트를 계단 하단까지 잇고, 난간을 따라 올라가는 경사로에 발높이를 맞췄다.

[수정 전](examples/920-entrance/before.webp) · [수정 후](examples/920-entrance/after.webp) · [실제 원본](https://map.snu.ac.kr/api/upload/default/F_BUILD_0000201.jpg) · [거리뷰](https://map.kakao.com/?panoid=1212805436&pan=349.0&tilt=12&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=490958.0&urlY=1101155.0)

서울대학교 캠퍼스맵 공식 사진 · 촬영일 미공개.

### 921동 생활관 체육관 앞 보행로

차도와 현관 사이에 이어지는 진입 통로의 포장 폭과 연석이 꺾이는 위치를 맞췄다.

[수정 전](examples/921-entrance/before.webp) · [수정 후](examples/921-entrance/after.webp) · [실제 원본](https://map.snu.ac.kr/api/upload/default/F_BUILD_0000202.jpg) · [거리뷰](https://map.kakao.com/?panoid=1212805438&pan=261.9&tilt=12&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=490963.0&urlY=1101131.0)

서울대학교 캠퍼스맵 공식 사진 · 촬영일 미공개.

[Mapillary 사진의 이용 조건](https://help.mapillary.com/hc/en-us/articles/115001770409-CC-BY-SA-license-for-open-data) · [2023년 법학도서관 사서 기고](https://librarian.nl.go.kr/LI/contents/L30201000000.do?id=45932&schBcid=BBSMSTR_451&schM=view)
