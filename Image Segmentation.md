### Image Segmentation (영상 분할)

#### 디지털 영상을 여러 개의 픽셀 집합으로 나누는 과정

영상을 해석하기 쉬운 방식으로 단순화하거나 변환하기 위하여 분할 작업을 수행한다. 각 픽셀에 라벨링을 진행하여 해당 픽셀이 어떠한 사물에 종속되는 지 구분할 수 있게 된다. 분할을 이용하면 물체를 구분할 수 있을 뿐만 아니라 이미지 내에서 물체의 위치도 알 수 있다. 

<p align="center">
<img src="https://miro.medium.com/v2/resize:fit:800/1*9cLgTN_qKJusj54j2VbJrg.jpeg" width= 400px height=300px>
</img>
</p>

종류는 크게 Semantic Segmentation, Instance Segmentation, Panoptic Segmentation으로 나뉜다. 

1. Semantic Segmantation
   : 클래스와 카테고리로 픽셀을 구분하는 방식이다. 동일한 클래스 내의 사물을 구분하지는 못한다.

<p align="center">
<img src="https://nanonets.com/blog/content/images/2020/08/1_wninXztJ90h3ZHtKXCNKFA.jpeg" width= 300px height=200px>
</img>
</p>
2. Instance Segmentation
   : 객체의 종류에 따라서 픽셀을 구분하는 방식이다. 객체가 속한 클래스나 카테고리를 알 수는 없다.

<p align="center">
<img src="https://production-media.paperswithcode.com/thumbnails/task/task-0000001409-8a59a7e1.jpg" width= 300px height=200px>
</img>
</p>

3. Panoptic Segmentation
   : Semantic segmentation과 instance segmentation을 결합한 방식이다. 각 픽셀의 클래스를 구분할 수 있고 동일한 클래스에 속하는 객체의 종류를 구분할 수 있다. 

<p align="center">
<img src="https://production-media.paperswithcode.com/tasks/Screenshot_2019-11-22_at_15.02.02_Vap58hO.png" width= 300px height=200px>
</img>
</p>

#### 관련 용어
1. Ground truth
   : 분할 알고리즘의 성능을 평가하기 위해 사용되는 직접적 관찰과 측정을 통한 정확한 영상 분할을 의미한다. 사람이 사물의 경계를 구분하기 위해 수동으로 작업이 포함된다.
2. Region of Interest(ROI)
   : 데이터 세트 내에서 관찰하고자 하는 영역.(i.e. 종양의 크기를 측정하기 위한 종양의 경계)

---
#### Reference
- https://en.wikipedia.org/wiki/Ground_truth
- https://www.linkedin.com/pulse/image-segmentation-10-concepts-5-use-cases-hands-on-guide-updated
- https://en.wikipedia.org/wiki/Region_of_interest
