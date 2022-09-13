# HTTP / HTTPS / RESTful

## Socket vs HTTP

### 1. Socket

![스크린샷 2022-09-13 오전 11 09 47](https://user-images.githubusercontent.com/46097621/189791849-ab2d4925-adb5-4f99-8a3e-46555d2c29a2.png)

Socket 통신은 `한번 연결에 성공` 하면, 연결이 계속 유지 된다. 

연속적(실시간)으로 데이터를 받아야 하는 경우인 실시간 스트리밍, 채팅 서비스에 사용 된다.

또한, 양방향 통신인 관계로 Client가 Server로, Server가 Client로 데이터를 요청 할 수 있다.

### 2. HTTP

![스크린샷 2022-09-13 오전 11 15 58](https://user-images.githubusercontent.com/46097621/189792499-d1cefef0-9970-46c2-97a3-249ec0120704.png)

HTTP 통신은 Client에서 데이터가 필요할 때마다 Server에 요청하고, Server는 요청한 데이터에 응답하고 `바로 연결이 종료`된다.

이 처럼 HTTP 통신은 `단방향 통신`이다.

(Client만 Server에 요청 할 수 있고, Server는 Client에 요청할 수 없다.)

이 방식이 좋은 점은 Server의 부하를 줄여준 다는 것이다.

## HTTP 메시지

Client가 Server에 무엇인가를 요청할 때는 일정한 형식을 갖춘 `텍스트 기반의 메시지`로 변환해서 전달해야 한다.

이 메시지의 형식을 `HTTP 메시지`라고 한다.








### 참고 자료

https://babbab2.tistory.com/70?category=831129