### SLAM(Simultaneous Localization and Mapping)
#### 동시적 위치 추정 및 지도 작성

스스로 위치지도를 만들어 내는 기술. 기기의 주변 환경 지도를 작성하는 동시에 기기의 위치를 작성된 지도 안에서 추정하는 방법이다. SLAM 알고리즘이 탑재된 기기는 바퀴 회전수와 카메라 및 기타 영상 센서에서 가져온 데이터등을 이용해 필요한 움직임의 양을 파악(위치추정) 할 수 있고 주변 환경의 장애물 지도를 생성(지도작성)한다.

### 종류
1. Visual SLAM: 카메라로 주변을 촬영하고 촬영된 사진의 연관성을 분석하여 위치를 인식하고 지도를 작성하는 방식. 
여러 특징점의 정보를 수식으로 계산하여 자기 위치를 알아낸다. 로봇청소기는 바퀴 지름과 회전 횟수도 사용하여 이동 거리와 위치를 파악한다.
2. LiDAR SLAM:
레이저 빛을 쏘고 빛이 반사되어 돌아 온 시간을 계산해 주변을 인식하는 방식. 360도로 레이저를 발사해서 벽이나 장애물의 굴곡을 탐지, 거리를 측정하는 데 별도의 데이터 처리 없이 확인 가능 한 것이 장점이다. 
3. 융합 SLAM: 비주얼과 라이더 방식을 융합한 SLAM. 딥러닝 기술을 적용하여 보다 유연하게 주변 상황 변화에 대처할 수 있게 되었다. 

<p align="center">
<img src="https://mblogthumb-phinf.pstatic.net/MjAxODA1MjhfMjcx/MDAxNTI3NTA5NzMxMTQw.iTN31_4izVA3PtQ4O92xIiQLl4QlOHNcUdG17dA6990g.WZl7wS322HAmNMqdDjALsKbYQMWupb59XssohG76E1og.PNG.kusarfirst/image.png?type=w800" width=300 height=200> </img>
</p>

---
#### Reference
- https://kr.mathworks.com/discovery/slam.html
- https://www.lgdlab.or.kr/contents/6