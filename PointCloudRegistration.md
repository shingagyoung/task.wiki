### Point Cloud Registration
#### 여러 좌표계 상의 포인트들을 공통의 좌표계에 정렬하는 방식.

1. **Initial Registration**: 정확한 point cloud registration을 위한 초기 alignment 작업. 

2. **Refine Registration**: Point 간의 차이를 계산하는 작업.
    
3. **Iterative Closest Point (ICP)**: 서로다른 두 개의 point cloud를 정합시키는 대표적인 알고리즘. 

<p align="center">
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F5Wa3H%2Fbtrc7mwjiJM%2FNbZQnUKP9vNUAQUgCfJok0%2Fimg.png" width=300 height=200 class=center> </img>
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FECtDm%2FbtrcOSqAxr5%2F6kJaKRf2uRgIvMJPnXJW7K%2Fimg.png" width=300 height=200 class=center> </img>
<p align="center">
서로 다른 시간에서 측정된 두 센서 데이터
</p>
</p>


<p align="center">
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FuTYz2%2Fbtrc1frLqh8%2FZekYzRy4fuLiahjuabIJ91%2Fimg.png" width=400 height=300 class=center> </img>
<p align="center">
위의 두 point cloud 정합
</p>
</p>

---
#### Reference
- https://paperswithcode.com/task/point-cloud-registration
- https://define.tistory.com/entry/Iterative-Closest-Point
- 