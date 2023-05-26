## 로컬 개발 테스트 환경 구성 방법

### 선행 작업 

먼저 아래의 구성을 끝낸 상태라고 가정한다. 

[🖥 로컬환경 구성 방법](https://github.com/The-Gleaners/streaming-system/wiki/%5BDev%5D-%EB%A1%9C%EC%BB%AC-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1-%EB%B0%A9%EB%B2%95)

AVRO 스키마를 활용하는 모듈이라면 도커가 구동된다는 가정하에 아래의 URL에 접속한다. 
+ http://localhost:8080/ui/clusters/local/schemas/

정상적으로 AVRO 등록 태스크가 수행되었다면, 아래와 같이 보여야한다.

<img width="1505" alt="Screenshot 2023-05-26 at 16 00 22" src="https://github.com/The-Gleaners/streaming-system/assets/22961251/2764140f-e6b3-4ad6-bad1-d817c84f1b0f">

이 작업이 끝났다면 아래와 같은 방식으로 테스트를 수행할 수 있다. 

### 메시지 프로듀싱 & 컨슘 테스트 방법 


