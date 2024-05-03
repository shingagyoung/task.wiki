### ARKit
#### 증강현실 애플리케이션과 게임을 제작하기 위해 Apple에서 제공하는 API.

ARKit은 기기의 움직임, 현장의 움직임, 화면 구성에 대한 이해를 통해 AR 경험을 만들어 내는데 사용되는 API이다.

<p align="center">
<img src="https://docs-assets.developer.apple.com/published/1c96f38b49/rendered2x-1707421735.png" width = 300 height = 200 class=center> </img>
</p>

1. color and depth frame: 
   - ARFrame: 위치 추적 정보를 포함한 비디오 이미지를 제공하는 클래스. capturedDepthData, sceneDepth, smoothedSceneDepth로 depth정보를 알 수 있음.
2. tracking and detection world: 
   - WorldTrackingProvider: 주변 사물의 앵커와 디바이스의 방향이나 자세에 대한 실시간 정보를 제공하는 클래스.

---
#### Reference
- https://en.wikipedia.org/wiki/ARKit
- https://developer.apple.com/documentation/arkit/arframe
- https://developer.apple.com/documentation/arkit/worldtrackingprovider