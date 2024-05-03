### Restful API
#### REST 아키텍처를 준수하는 API

API는 두 컴퓨터 시스템이 인터넷을 통해 정보를 교환하기 위해서 사용하는 인터페이스이다. REST 아키텍처는 아래 6가지 디자인 원칙을 준수하여 만들어진 API를 지칭한다.

<p align="center">
<img src="https://devhub.in.th/media/cover/api_application_programming_interface.jpg" width=300 height=200> </img>
</p>

1. 균일한 인터페이스: 요청이 어디에서 오는 지와 무관하게 동일한 리소스에 대한 모든 API요청은 동일하게 보여야 한다. 
2. 클라이언트-서버 decoupling: 클라이언트와 서버 애플리케이션은 서로 독립적이어야 한다.
3. Stateless: 정보를 제공하는 서버 애플리케이션은 클라이언트 요청과 관련된 데이터를 저장할 수 없다.
4. Caching: 리소스를 클라이언트나 서버 측에 캐싱할 수 있어야 한다. 
5. 계층 구조: 클라이언트와 서버 통신 사이에 다수의 중개자가 존재할 수 있다. 이때 중개자와의 통신 여부를 클라이언트나 서버가 알 수 없도록 해야한다.
6.  Code-on-demand: 일반적으로 정적 리소스를 전송하지만, 특정한 경우에는 응답에 실행 코드를 포함할 수도 있다.


#### Reference
---
- https://www.ibm.com/kr-ko/topics/rest-apis
- 