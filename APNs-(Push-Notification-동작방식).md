# APNs (Push Notification 동작방식)

## Push Notification 이란?

![스크린샷 2022-09-28 오전 9 51 49](https://user-images.githubusercontent.com/46097621/192663030-9443a3cd-428c-4d7d-b717-0960a7371bd2.png)

위와 같은 메시지가 나오는데 이 알람 메시지를 Push Notification이라고 한다.

### 1. Push Notification은 왜 필요할까?

IOS 앱은 Background 상태가 되면 모든 처리 기능이 제한된다.

Background 상태에선 배터리 수명을 절약하기 위하여 제한된 기능만 수행한다.

그러나 Background 상태에서 앱이 사용자에게 `중요한 사실`을 알려줘야할떄가 있는데

바로 이 때 Push Notification를 사용하는 것이다. 

사용자에게 Push Notification을 보내주는 Push Server가 존재하고 이 Push Server는 앱에 알람을 보내게 되는 것이다.

Push Server는 사용자에게 알람을 보내고자 할때 Push Notification을 통하여 보낼 수 있고 아래 세 가지 작업이 가능하다. 

- 짧은 텍스트 메시지 표시

- 짧게 소리 울리기

- 앱 아이콘 배지 숫자 설정

## APNs 란?

Apple Push Notification Service의 약자이다. 

서드파티(Push Server) 개발자가 우리 앱에 푸시 알람을 보낼 수 있도록 Apple에서 만든 `알림 서비스 플랫폼`이다.

![스크린샷 2022-09-28 오전 10 05 25](https://user-images.githubusercontent.com/46097621/192664260-e69e3766-367b-41ae-9536-58d33d8e3d04.png)

위 처럼 보내면 될 것 같지만 

Apple은 Provider(Push Server)가 앱에 직접 알람을 보내는 것을 허락하지 않는다. 오직 APNs라는 플랫폼을 통해서 보내야 한다.

![스크린샷 2022-09-28 오전 10 11 53](https://user-images.githubusercontent.com/46097621/192664908-1be29f32-b1c9-462e-b18d-cf9585c9e447.png)

이렇게...

## 푸시 알람 동작 방식

Push Server는 어떻게 많은 사용자 중에 내 App을 찾아서 푸시 알람을 보낼까?

### 1. 푸시 알람을 위한 필수 동작

**1) App이 APNs에게 Device Token을 요청한다.**

Device Token이란 푸시가 전송되는 App의 주소라고 생각하면 좋다.

Device Token은 APNs에서 얻을 수 있다. 

![스크린샷 2022-09-28 오전 10 24 47](https://user-images.githubusercontent.com/46097621/192666318-55ddd4fc-4296-4d8c-9251-6a8cc491e13b.png)

**2) APNs가 App에게 Device Token을 알려준다.**

![스크린샷 2022-09-28 오전 10 25 59](https://user-images.githubusercontent.com/46097621/192666423-ea3066ca-2a01-4ad7-b123-e10679d7510b.png)

**3) App이 Push Server에게 Device Token을 보낸다.**

![스크린샷 2022-09-28 오전 10 27 07](https://user-images.githubusercontent.com/46097621/192666524-00e178d9-2ac1-4f6d-9932-a1c798c1f12d.png)

### 2. 푸시 발생 동작 방식

**1) Push Server는 푸시를 보내고 싶을 때, APNs에게 Device Token과 데이터를 보낸다.**

App으로부터 받은 `Device Token`과 `데이터(메시지)` 이 두가지를 APNs에게 보낸다.

![스크린샷 2022-09-28 오전 10 29 50](https://user-images.githubusercontent.com/46097621/192666812-b2d6e3fe-dcbd-4b89-b122-51d2eb942a76.png)

이때, APNs와 Provider는 `TLS` 통신을 하기 떄문에 Push Server에 `인증서`가 준비되어 있어야 한다.

**2) APNs는 해당 Device Token으로 데이터를 보낸다.**

![스크린샷 2022-09-28 오전 10 31 35](https://user-images.githubusercontent.com/46097621/192667009-319090fb-fda1-4e6d-b5d1-ba39a43c93a4.png)

**3) 내 Device에 푸시 알람이 뜬다.**

Background 상태이면 OS에서 처리해서 띄우고, 

Foreground 상태이면 AppDelegate에 정의해놓은 방식 대로 App위에 띄울 것이다.

## Device Token 이란?

푸시가 전송되는 App의 주소라고 생각하면 된다.

애플에서 정한 고유 식별자를 포함시킨 NSData 형태로, 해독을 APNs만 할 수 있다.

각 앱 Instance는 APNs를 등록할 떄마다 고유한 Device Token을 수신한다.

## 푸시 알람의 데이터 형식

JSON 형태여야 하고, payload가 256byte를 초과하지 않는 작은 크기여야 한다. 

        {
            "aps":
            {
                "alert": "안녕하세요",
                "사운드": "기본 값"
            }
        }

Push Server에서 이를 맞춰서 APNs에게 보내줘야 한다.

참고로 APNs 방식 말고 FCM 방식을 사용하면 인증서를 갱신할 필요가 없다.

## 인증서 발급 방법

아래 링크 참고 

https://babbab2.tistory.com/57?category=831129

### 참고 자료

https://babbab2.tistory.com/63