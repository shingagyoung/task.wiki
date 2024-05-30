### Docker
#### Linux의 응용 프로그램들을 프로세스 격리 기술들을 사용해 컨테이너로 실행하고 관리하는 오픈 소스 프로젝트.

응용 프로그램을 서로 다른 환경에서도 일관되게 실행할 수 있고, 개발 환경과 운영 환경 사이의 차이로 인한 문제를 줄일 수 있다. 개발 및 배포 프로세스를 간소화 하기위해 사용한다.

예를 들어, 워드프레스 같은경우 Apache, PHP, MySQL이 하나의 셋트로 버전이 맞아야 동작하게 된다. 그런데 새로 개발한 것은 PHP가 이전보다 올라간 버전이고, 같은 서버에 배포해야 할 경우 문제가 생긴다. 이전에 개발한 것을 php를 올리거나 새로 개발한 것도 이전 php 버전에 맞춰서 개발할 지 선택하고 그에 맞게 수정이 필요하게 된다. 
컨테이너를 사용하면, 하나의 컨테이너에 개발 환경과 사용되는 라이브러리 등 애플리케이션을 실행하는 데 필요한 모든 것들을 넣어둘 수 있기 때문에 이러한 문제를 해결할 수 있게 된다. 컨테이너 1에는 version 1로 동작하는 개발 환경을 , 컨테이너 2에는 version 2로 동작하는 개발 환경을 구성할 수 있는 것이다.


<p align="center">
<img src="https://www.altexsoft.com/static/blog-post/2023/11/50d965c7-b468-4de6-ad45-d8c8cb385a02.jpg" width=400 height=300></img>
</p>

*컨테이너: 애플리케이션과 개발 환경을 격리된 공간에서 실행하는 단위.

### 가상화의 종류
<p align="center">
<img src="https://mblogthumb-phinf.pstatic.net/MjAxOTA3MzBfMjc2/MDAxNTY0NDc1MDYzNDM3.Trouf4TG1sg2B8a6LsMdq9IEO-MAefu7-74Dobq35kgg.1gqswwuinmH19Ldj22dgS3LTOWcFBF6ir4f3i8fP2YEg.PNG.shakey7/image.png?type=w800" width=400 height=300></img>
</p>

1. **서버 가상화**: 하나의 물리적 서버 호스트에서 여러 개의 서버 운영 체제를 guests로 실행할 수 있도록 해주는 software architecture. `HOST OS` 위에 `Hypervisor`가 있고, `Hypervisor`에 의해 생성, 관리되는 OS를 `GuestOS`라고 지칭한다. 
    - 한계: 서버 가상화는 이미지 거대화, 완벽한 운영체제를 만들어 낼 수는 있지만 성능이 느리고 용량상 부담이 있다. 

2. **컨테이너 기반 가상화**: Process 단위의 격리 환경을 만드는 방식으로 서버 가상화의 단점을 보완할 수 있는 방안이다. Container 내부에는 애플리케이션 실행을 위한 lib 및 실행 파일만 존재한다. 그렇기 때문에 이미지로 만들었을 때 용량이 서버가상화 방식보다 크게 줄어들게 된다. 
    



---
#### Reference
- https://ko.wikipedia.org/wiki/%EB%8F%84%EC%BB%A4_(%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4)
- https://mvje.tistory.com/161
- https://alphalok.tistory.com/entry/%EB%8F%84%EC%BB%A4Docker%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80-Docker%EC%9D%98-%EC%A0%95%EC%9D%98-%EA%B3%B5%EC%8B%9D%EB%AC%B8%EC%84%9C-%EA%B8%B0%EC%A4%80-%EC%95%84%EA%B3%BC%EB%85%B8%ED%8A%B8
