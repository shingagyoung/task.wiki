### Point Cloud Registration
#### 여러 좌표계 상의 포인트들을 공통의 좌표계에 정렬하는 방식.

1. **Initial Registration**: 정확한 point cloud registration을 위한 초기 alignment 작업. 

2. **Refine Registration**: Initial registration 작업 이후 ICP나 Generalized-ICP와 같은 Point cloud 정합 알고리즘을 이용하여 추가적으로 진행하는 points 정제 작업.
    
<p align="center">
<img src="https://shorturl.at/gzMSW" width=300 height=200 class=center> </img>
<p align="center">
Initial, Refine registration
</p>
</p>

3. **Iterative Closest Point (ICP)**: 서로 다른 두 개의 point cloud를 정합시키는 대표적인 알고리즘. 

<p align="center">
<img src="https://www.researchgate.net/profile/Thomas-Puiseux/publication/342778482/figure/fig23/AS:911012739969025@1594213771290/Illustration-of-the-Iterative-closest-Point-algorithm-procedure-Note-that-a-prior-step.png" width=400 height=300 class=center> </img>
<p align="center">
Iteration을 거치며 두 point cloud를 정합하는 과정
</p>
</p>

---
#### Reference
- https://paperswithcode.com/task/point-cloud-registration
- https://define.tistory.com/entry/Iterative-Closest-Point
- https://www.researchgate.net/figure/Illustration-of-the-pipeline-for-point-cloud-alignment-a-Initial-matches-found-using-the_fig6_337930855
- https://discuss.luxonis.com/d/1381-multi-device-point-cloud-alignment
  