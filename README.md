# 관악캠퍼스 차도·보행로와 관악산 등산로 비교

왼쪽은 b92cf7c의 게임 화면이고 가운데는 pr/campus-roads에서 같은 카메라로 촬영한 화면이다. 오른쪽 링크에서 비교에 사용한 현장 사진을 확인할 수 있다. [기준 main 커밋](https://github.com/yj-yu/gwanak-rpg/commit/b92cf7c8d9d8adcefd9d3c78b3b1981adb381d0a)

| 장소 | 수정 전 | 수정 후 | 실제 사진 |
| --- | --- | --- | --- |
| 정문 광장 | [광장 전경](gate/before.webp) | [광장 전경](gate/after.webp) | [서울대사람들 제70호 정문 광장 사진](https://people.snu.ac.kr/70/10) |
| 906동 대학원생활관 중정 | [중정과 현관](residence/before.webp) · [보행로 분기](residence/before-ground.webp) | [중정과 현관](residence/after.webp) · [보행로 분기](residence/after-ground.webp) | [서울대 캠퍼스맵 중정 원본](https://map.snu.ac.kr/api/upload/default/F_BUILD_0000198.jpg) |
| 301동 제1공학관 서쪽 | [남향 횡단보도](engineering/before.webp) | [남향 횡단보도](engineering/after.webp) | [카카오맵 2026년 8월 로드뷰](https://map.kakao.com/?panoid=1213023443&pan=173&tilt=15&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=489381.0&urlY=1097382.0) |
| 관악산 기상레이더 남쪽 능선 | [등산로에서 본 능선](ridge/before.webp) | [등산로에서 본 능선](ridge/after.webp) | [Guillaume 1995의 능선 사진](ridge/real.webp) |

## 촬영 지점과 비교 방법

게임 좌표는 (x, y, z) 순서이며 y가 높이다. 두 버전의 시점, 시선, 화각, 화면 비율을 고정했다. 표의 수치는 소수점 둘째 자리까지 반올림했다.

| 장소 | 게임 카메라 위치 | 바라보는 지점 | 수직 화각 | 해상도 |
| --- | --- | --- | --- | --- |
| 정문 광장 | (−249.45, 57.46, −516.82) | (−229.04, 26.53, −476.17) | 49.45° | 1200 × 800 |
| 906동 중정 | (606.57, 81.20, −37.12) | (625.91, 84.97, −52.51) | 44.51° | 1440 × 810 |
| 906동 보행로 분기 | (612.00, 85.11, −32.00) | (625.00, 79.32, −45.00) | 48° | 1440 × 810 |
| 301동 서쪽 도로 | (88.01, 152.05, 1329.96) | (89.47, 148.84, 1341.87) | 77° | 1200 × 720 |
| 기상레이더 남쪽 능선 | (1177.00, 545.87, 2148.20) | (1145.71, 600.16, 1975.76) | 57° | 720 × 960 |

- **정문 광장**은 대학이 공개한 전경에서 ‘샤’ 조형물의 양발과 꼭짓점 등 여섯 기준점을 맞춰 내려다봤다. 정문 주변 포장의 월계수 무늬와 중앙 정장의 위치를 비교할 수 있다. [서울대사람들 제70호](https://people.snu.ac.kr/70/10)
- **906동 중정**은 2016년 3월 24일 오전 10시 48분에 찍힌 캠퍼스맵 사진을 기준으로 서북쪽에서 현관을 바라봤다. 보조 화면에서는 밝은 석재 보행로가 중앙 잔디를 돌아 양쪽 출입구로 연결되는 모습을 확인할 수 있다. [서울대학교 캠퍼스맵 시설 안내](https://map.snu.ac.kr/web/facility_detail.action?lat_val=37.46248&lon_val=126.95835&convinType=Y&inst_seq=207)
- **301동 서쪽 도로**는 2026년 8월 3일 오후 3시 카카오 로드뷰의 위치(북위 37.449972°, 동경 126.951996°)에서 남쪽 173°, 아래로 15°를 바라봤다. 촬영차 높이와 화각은 사진에 맞춰 추정했다. 전경의 흰 삼각표시, 횡단보도 도색, 그 너머의 황백색 과속방지턱을 차례로 비교할 수 있다. [남쪽에서 본 과속방지턱](https://map.kakao.com/?panoid=1213023441&pan=177&tilt=23&zoom=0&map_type=TYPE_MAP&map_attribute=ROADVIEW&urlX=489382&urlY=1097357)
- **관악산 능선**은 사진의 초 단위 GPS 좌표(북위 37.442500°, 동경 126.964167°)에서 15.76m 떨어진 등산로 위에 눈높이 1.64m의 카메라를 두었다. 북쪽 레이더를 기준으로 전경 흙길과 너럭바위를 맞췄다. 그 뒤 약 65m 구간에는 능선 양옆을 따라 드러난 화강암 22곳과 바위틈의 낮은 수목을 배치했다. 개별 바위의 위치와 크기는 사진을 바탕으로 근사했다. [OpenStreetMap 등산로](https://www.openstreetmap.org/way/337498790)

## 현장 사진 출처와 이용 조건

정문과 906동 현장 사진은 서울대학교, 301동 로드뷰는 카카오맵이 제공한다. 표의 링크를 누르면 각각 원 제공처에서 볼 수 있다.

능선 사진 «Radar at Gwanaksan»은 Guillaume 1995가 2017년 2월 18일 촬영했다. ridge/real.webp는 원본 전체 프레임을 717 × 960으로 축소해 WebP로 변환한 이미지이며, 원본과 같은 CC BY-SA 4.0으로 제공한다. [Wikimedia Commons 원본·작가·촬영 정보](https://commons.wikimedia.org/wiki/File:Radar_at_Gwanaksan.jpg) · [CC BY-SA 4.0 이용 조건](https://creativecommons.org/licenses/by-sa/4.0/)
