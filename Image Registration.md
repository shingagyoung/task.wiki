### Image Registration (영상 정합)

#### 서로 다른 영상을 변형하여 하나의 좌표계에 나타내는 처리 기법.

서로 다른 센서, 깊이, 시간과 각도에서 측정된 영상들을 하나의 좌표계에 나타내어 영상들이 어떻게 대응되는 지 알 수 있다. 영상 간의 매칭점을 찾아 매칭점을 바탕으로 Transformation Matrix를 예측하며, 예측된 matrix는 영상을 변환시켜 줄 때 사용 된다. 

<p align="center">
<img src="https://3dqlab.stanford.edu/wp-content/uploads/2023/04/registered-final.png" width= 400px height=250px class="center">
</img>
</p>

영상 정합의 종류는 크게 단일 방식 정합과 여러 방식 정합으로 나뉜다. 

1. 단일 방식 정합
   : 한 가지 측정 장치에서 얻어진 영상만을 정합하는 방식.
2. 여러 영상 방식 정합
   : 서로 다른 측정 장치에서 얻어진 영상들을 정합하는 방식.

의료분야에서 동일한 환자의 동일한 모달, 동일한 환자의 다양한 모달, 서로 다른 환자의 동일한 모달을 파악하기 위하여 사용 된다. 
1. 동일한 환자의 동일한 모달
   : 시간의 흐름에 따라 어떠한 변화가 있는지 확인 가능.

   <p align="center">
   <img src="https://pebpung.github.io/assets/img/2022/Axial-view-of-T1-T1ce-T2-and-Flair.png" width= 300px height=150px>
   </p>

2. 동일한 환자의 다양한 모달
   : 서로 다른 모양의 모달을 이용하여 더욱 풍부한 정보를 얻을 수 있음.

   <p align="center">
   <img src="https://pebpung.github.io/assets/img/2022/2020-11-09-segmentation-for-medical-image-6-atlas-based-methods-01.png" width= 300px height=150px>
   </p>

3. 다른 환자의 동일한 모달
   : 기존에 존재하는 라벨 정보를 활용하여 라벨이 없는 새로운 영상에 라벨을 추가할 수 있음.
   <p align="center">
    <img src="https://images.velog.io/images/khp3927/post/082ec579-2b77-4bb7-836c-fbe20a8f2f0b/Untitled%20(3).png" width=300px height=150px>
   </p>

---
#### Reference
- https://ko.wikipedia.org/wiki/%EC%98%81%EC%83%81_%EC%A0%95%ED%95%A9
- https://pebpung.github.io/registration/2022/01/30/Registration-1.html
