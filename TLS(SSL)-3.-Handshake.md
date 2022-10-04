# TLS(SSL) 3. Handshake

## Handshake 란?

사전적 의미로 '악수'라는 뜻이다.

실제 데이터를 주고 받기 전,

서버와 클라이언트가 서로 악수를 하며 연결할 수 있는지 상태를 살피는 것이다.

먼저 TLS에선, 클라이언트는 서버의 인증서를 받아 서버의 무결성을 확인하고,

서버가 신뢰할 수 있는 서버라면, 암호화 통신에 사용할 대칭키를 서버의 공개키로 암호화 하여 전달한다.

그 뒤로 클라이언트의 대칭키를 알아낸 서버는 그 대칭키로 암호화를 하여 서로 데이터를 주고 받는다.

여기서 데이터를 주고 받기 바로 전,

서버의 무결성 확인하고 대칭키를 전달하는 과정

이 과정이 바로 TLS의 `Handshake`를 통해서 이루어진다.

이 과정 외에도,

서로 TLS version을 확인하고 암호화 방식, 해시 방식을 협상하는 것도 해당된다.

Wireshark로 [www.naver.com](http://www.naver.xn--com-568n/)에 TLS로 접속하려 할 때,

실제 패킷이 어떻게 오가는지도 확인하면서 TLS Handshake 과정을 살펴 보자

## TLS의 HandShake

![스크린샷 2022-10-04 오후 2 26 43](https://user-images.githubusercontent.com/46097621/193741273-7e9b3902-5fa6-4693-b2c3-76cef4ce1b92.png)

### 1. Client Hello (Client)

가장 첫 번쨰 단계에서 클라이언트는 서버에 접속한다.

클라이언트가 서버에게 Client Hello라는 메세지를 보낸다.

![스크린샷 2022-10-04 오후 2 28 53](https://user-images.githubusercontent.com/46097621/193741546-96c7aba7-4d44-4fd7-83ef-f4f74f115c3a.png)

실제 Client Hello라는 패킷을 보내는데

그 패킷 안에 들어 있는 메세지 정보는 다음과 같다.

![스크린샷 2022-10-04 오후 2 33 47](https://user-images.githubusercontent.com/46097621/193742201-43876745-fd51-4eb8-b458-eefb61cec3f0.png)

Client에서 사용하는 TLS version이다.

![스크린샷 2022-10-04 오후 2 34 34](https://user-images.githubusercontent.com/46097621/193742309-a81d7c82-c5b1-4dab-b870-261b1bbb2731.png)

Client가 지원하는 암호화 방식들인데

(대칭키 암호화 시스템 + 공개키 암호화 시스템 + 해시함수)

서버와 클라이언트가 서로 지원하는 암호화 방식이 다를 수 있으니,

Handshake를 통해 어떤 암호화 방식을 사용할 것인지를 정해야한다.

![스크린샷 2022-10-04 오후 2 35 40](https://user-images.githubusercontent.com/46097621/193742426-14a950c7-bfcd-43a3-a820-d7e6454e63bb.png)

클라이언트에서 생성한 난수인데 이는 나중에 대칭키를 만들 때 사용한다.

![스크린샷 2022-10-04 오후 2 39 35](https://user-images.githubusercontent.com/46097621/193742918-56385f08-035d-4e0c-bcb6-07787f0f8c6e.png)

TLS 통신에서 Handshake를 하는 과정은 당연히 시간이 소요되는 작업이다.

이 작업을 매번 연결 할 때마다 하려면 시간적으로 너무 비효율적이니,

최초 한번의 Handshake만 Full Handshake를 하기로 하자! 해서 사용하는 것이 Session ID이다.

![스크린샷 2022-10-04 오후 2 44 12](https://user-images.githubusercontent.com/46097621/193743540-280028af-f8a0-4617-91f5-370966d4e0ab.png)

최초 Handshake에선 Session ID가 0으로 없고, 이후 이어지는 Server Hello 메세지를 통해 서버는 Session ID를 보내준다.

그러면 클라이언트는 이 Session ID를 로컬에 저장해 둔다.

이제 다시 이 서버와 Handshake를 맺을 땐, 이 이전에 로컬에 저장해 뒀던 Session ID를 보내면

서버에선 이 Session ID를 다시 사용해도 좋다고 하면 ServerHello에 같은 Session ID를 보내준다.

그렇게 되면, 서버의 인증서를 확인하고 암호화 방법을 선정하고 대칭키를 교환하는 등의 작업을 하지 않는다.

![스크린샷 2022-10-04 오후 2 46 17](https://user-images.githubusercontent.com/46097621/193743814-72aa63b1-3602-4adb-8d94-c198f06466d6.png)

서버의 이름을 표시하는 부분인데

기존까지는 IP 주소와 도메인이 1대1 대응이라 인증서를 사용함에 문제가 없었지만,

요즘에는 IP 주소 하나에 여러 개의 도메인이 연결되기 때문에 문제가 된다.

(서버에서 발행한 인증서 하나에 모든 도메인을 명시하는 것이 사실상 불가능 하고 그렇다고 도메인마다 모든 인증서를 발급받는 것 또한 매우 비효율적임) 

따라서 IP 주소에 접속할 때, 어떤 도메인에 접속하는 지 명시하는 부분이 이 `SNI`이다.

SNI를 이용하면 물리적으로 동일한 서버에 존재하는 각기 다른 도메인들이 서로 다른 TLS인증서를 적용할 수 있다.

근데 좀 허술한 것은.. 위 패킷 사진에서도 보이듯이 이 SNI를 전송할 때 평문(암호화 하지 않음)으로 전송 한다.

따라서 스니핑이 가능하고, 사용자가 접속하고자 하는 도메인이 노출된다.

### 2. Server Hello (Server)

이번엔 클라이언트가 보낸 Client Hello에 대해 서버에서 응답을 하는 것이다.

![스크린샷 2022-10-04 오후 3 00 57](https://user-images.githubusercontent.com/46097621/193745846-b9a21e49-ba6d-4d29-b397-6a54eb1a4c5d.png)

Server Hello 메세지에 해당하는 정보는 다음과 같다.

거의 Client Hello와 동일 하다.

![스크린샷 2022-10-04 오후 3 05 41](https://user-images.githubusercontent.com/46097621/193746321-0a32ced7-9d97-49b5-9eb6-dbc4601e323c.png)

Server에서 사용하는 TLS Version

![스크린샷 2022-10-04 오후 3 06 14](https://user-images.githubusercontent.com/46097621/193746513-ec6676c3-1230-4ae0-a094-ffa7d5d5c886.png)

Client가 보낸 암호화 방식 중에 서버가 사용 가능한 암호화 방식을 선택하여 보낸다.

서버와 클라이언트가 암호화 방식에 대해 협상을 본 것이다.

![스크린샷 2022-10-04 오후 3 07 56](https://user-images.githubusercontent.com/46097621/193746663-467510f0-6428-40a5-8ce7-e3a98f7cdadc.png)

서버에서 생성한 난수인데

클라이언트와 동일하게 대칭키를 만들 떄 사용한다.

![스크린샷 2022-10-04 오후 3 08 32](https://user-images.githubusercontent.com/46097621/193746729-547cb748-d124-4c80-92fa-d66e9e728c18.png)

Client Hello에 Session ID가 0으로 왔다면 새로 Session ID를 생성해 보낼 것이고,

만약 Session ID가 0이 아니라면, 그 Session ID가 유효한지 확인하고 보낸다.

![스크린샷 2022-10-04 오후 3 09 24](https://user-images.githubusercontent.com/46097621/193746845-bddc6776-0a80-4926-8758-0750a3dbb72f.png)

Server에선 SNI를 비워서(Empty) 보낸다.

### 3. Server Certificate (Server)

서버의 인증서를 클라이언트에게 보내는 단계인데

필요에 따라 CA의 Certificate도 함께 전송한다.

![스크린샷 2022-10-04 오후 3 10 40](https://user-images.githubusercontent.com/46097621/193747008-e0dd2c13-b7af-4b86-a3c2-654c4ec5ed42.png)

패킷에서는 Hello Done까지 한번에 보내고 있다.

![스크린샷 2022-10-04 오후 3 11 10](https://user-images.githubusercontent.com/46097621/193747069-7bbd2e51-6778-402f-ab04-965aefce1475.png)

이제 클라이언트는 이 메세지를 통해 서버의 인증서가 무결한지 검증한다.

서버의 인증서에 대한 검증이 OK로 끝났으면,

이전에 주고 받았던 클라이언트의 난수와 서버의 난수를 조합하여 `pre master secret`이라는 키를 생성합니다.

바로 대칭키에 해당하는 부분이다.

이제 이 pre master secret(대칭키)를 서버의 공개키로 암호화 한다.

### 4. Server Hello Done (Server)

![스크린샷 2022-10-04 오후 3 16 12](https://user-images.githubusercontent.com/46097621/193747821-08e7f61f-fa1f-4c57-95b3-76e433fd1bc9.png)

서버가 클라이언트에게 보낼 메세지를 모두 보냈다는 뜻으로 보내는 메시지

### 5. Client Key Exchange (Client)

![스크린샷 2022-10-04 오후 3 22 05](https://user-images.githubusercontent.com/46097621/193748703-67e96dde-8d36-48f8-a6c0-095193b3543c.png)

클라이언트는 만들어둔 pre master secret 키를 서버의 공개키로 암호화한 것을 서버에게 보낸다.

### 6. Key Generation (Server & Client)

서로 암, 복호화 할 때 사용할 대칭키를 성공적으로 공유 했다 정도로 생각하자

### 7. Cipher Spec Exchange (Server & Client)

![스크린샷 2022-10-04 오후 3 25 54](https://user-images.githubusercontent.com/46097621/193749714-4dc2c6e5-55f6-42e8-b528-5f75f9bc06a9.png)

이 이후로 전송되는 모든 메세지는 '협상된 알고리즘과 키를 이용하여 암호화 한겠다'라는 일종의 알림메시지를 서로에게 보내는 것이다.

### 8. Finished (Server & Cleint)

Client와 Server가 TLS Handshake를 성공적으로 마치고 종료하는 부분이다.

### 추가) Application Data (Server & Cleint) 

![스크린샷 2022-10-04 오후 3 31 13](https://user-images.githubusercontent.com/46097621/193750040-51d56a39-964b-4cf5-b0f7-df5953b16da9.png)

Server와 Client가 서로 TLS로 암호화 통신을 하는 데이터 패킷이다.

### 참고 자료

https://babbab2.tistory.com/7?category=960153