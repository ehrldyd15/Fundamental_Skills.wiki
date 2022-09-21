# UDID / UUID

## UDID 

Unuque Devide Identifier

기기당 고유한 디바이스 식별값으로 `변경이 불가능`하다.

확인 방법은 `XCode -> Window -> "Shift + cmd + 2"`

![스크린샷 2022-09-21 오후 2 23 08](https://user-images.githubusercontent.com/46097621/191420944-f61c437e-0dc4-451d-b2a1-23673ecbc604.png)

여기서 값 확인이 가능하다.

## UUID

Universally Unique Identifier

8–4–4–4–12라는 5개의 그룹을 ‘-’ (하이픈) 으로 구분하고

실행 할 때마다 `값이 변하는 것이 특징`이다.

10^40개 이므로 앱을 실행할 때마다 랜덤 값을 부여

ex) 12345678–1234–abcd–1234–123456789012

출력 하는 방법은

        print(UUID())

위와 같다.

### 참고 자료

https://ios-development.tistory.com/201