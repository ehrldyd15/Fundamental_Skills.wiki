# URI와 URL

## URI와 URL의 차이

### URI

Uniform Resource Identifier의 약자이다. (톡합 자원 식별자)

인터넷에 있는 유일한 주소라고 한다.

`https://www.abcd.com/group?groud_id=3`

`group_id=3`이라는 추가 식별자가 붙어있다.

### URL

Uniform Resource Locator의 약자이다. (인터넷 상의 자원 위치)

`https://www.abcd.com/group`

여기에서 `https://www.abcd.com`이라는 서버에서 `group`이라는 곳에 자원이 위치하고 있다는 것을 나타낸다.

### 유일한 주소?

위에서 URI는 인터넷에 있는 유일한 주소라고 했다.

하지만 엄밀히 따지면 URL도 유일한 주소가 맞다.

![스크린샷 2022-07-19 오전 8 56 17](https://user-images.githubusercontent.com/46097621/179636353-19f4d468-7e19-4bd3-b703-52c1315abaca.png)

사실 URI는 URN, URL 둘 다 포함하고 있다.

`https://www.abcd.com/group`는 URL이자 URI이다.

`https://www.abcd.com/group?groud_id=3`는 식별자가 무조건 있어야 하기 때문에 URI지만 URL은 아니다.

참고로 URN은 Uniform Resource Name의 약자로 콘텐츠를 이루는 한 리소스에 대해, 그 리소스의 위치에 영향 받지 않는 유일무이한 이름이라 정의한다.

## 정리

`URI`는 인터넷에 있는 유일한 주소

`URL`은 인터넷 상의 자원 위치

모든 URL은 URI이다.

모든 URI은 URL이 아니다.

### 참고자료

https://shark-sea.kr/entry/iOS-URI%EC%99%80-URL-%EC%B0%A8%EC%9D%B4-URI-VS-URL?category=785515