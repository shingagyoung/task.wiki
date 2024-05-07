### Point Cloud Registration
#### 여러 좌표계 상의 포인트들을 공통의 좌표계에 정렬하는 방식.

1. **Initial Registration**: 정확한 point cloud registration을 위한 초기 alignment 작업. 

2. **Refine Registration**: Initial registration 작업 이후 ICP나 Generalized-ICP와 같은 Point cloud 정합 알고리즘을 이용하여 추가적으로 진행하는 points 정제 작업.
    
<p align="center">
<img src="https://www.researchgate.net/publication/337930855/figure/fig6/AS:941770540068864@1601547002057/Illustration-of-the-pipeline-for-point-cloud-alignment-a-Initial-matches-found-using-the.png" width=300 height=200 class=center> </img>
<p align="center">
Initial, Refine registration
</p>
</p>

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
- https://www.researchgate.net/figure/Illustration-of-the-pipeline-for-point-cloud-alignment-a-Initial-matches-found-using-the_fig6_337930855
- https://discuss.luxonis.com/d/1381-multi-device-point-cloud-alignment
  