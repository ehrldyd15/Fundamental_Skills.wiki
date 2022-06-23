# OAuth 2.0

OAuth2.0이란 각종 웹, 모바일 어플리케이션에서 타사의 API를 사용하고 싶을 때 권한 획득을 위한 프로토콜(Protocol)이다.

우리가 앱을 사용하다보면 페이스북로그인, 구글로그인, 네이버로그인, 애플로그인들이 그런것들이다.

그래서 우리는 특정앱에서 회원가입을 거치지 않고 기존에 이용하던 서비스들의 계정으로 로그인을 할 수 있다. (Auth 2.0의 장점)

## OAuth2.0의 장점

**1. 이용하려는 서비스 마다 회원가입이 필요없이 타사의 정보를 활용하여 로그인 가능**

**2. 타사의 정보를 통해 특정 사이트를 이용한다는 것에는 어느정도의 리스크가 존재하나 직접 타사의 아이디와 비밀번호를 입력하는 예전 방식보다는 안전함**

**3. 정보는 회원정보 뿐만 아니라 기타 API에 대한 정보에도 접근이 가능하다.**

## Authentication vs Authorization

- Authentication: 인증

- Authorization: 허가

두 단어의 개념을 유심히 살펴봐야 한다.

일반 로그인은 아이디와 비밀번호를 통해서 Authentication(인증)을 받는 방식이라면

OAuth2.0은 타사 서비스의 이메일 정보에 우리가 만든 서비스의 접근을 Authorization(허가)하여 사용자를 Authentication(인증)한다.

## OAuth2.0을 통한 Authorization 과정

**용어정리**

| 용어 | 의미 |
| ------ | ------ |
| Client | 사용자가 사용하려는 우리가 만든 서비스 |
| Resource Server | 서비스에 자신의 API를 제공하는 타사 서비스 |
| Resource Owner | 타사 서비스 API의 정보의 주인, 즉 우리가 만든 서비스를 타사 서비스를 통해 이용하려는 사용자 |

### 1단계

우리가 만든 Client가 Resource Server의 API를 사용한다고 Resource Server에 등록해야 한다.

![스크린샷 2022-06-23 오전 10 00 52](https://user-images.githubusercontent.com/46097621/175185349-17dee759-2ca5-4506-b568-e1ef95673964.png)

위와 같이 Resource Server는 이 Client를 식별할 수 있는 Client ID와 Client Secret을 발급한다.

### 2단계

이 후 Resource Owner가 우리가 만든 Client에서 Apple 계정으로 로그인을 요청한다.

![스크린샷 2022-06-23 오전 10 05 27](https://user-images.githubusercontent.com/46097621/175185781-9c167ce7-ddda-4745-99e5-ea163b3d669d.png)

### 3단계

Client는 Resource Owner에게 Resource Server의 로그인 창을 띄어준다.

![스크린샷 2022-06-23 오전 10 06 39](https://user-images.githubusercontent.com/46097621/175185867-e9f2ed22-c8ce-4449-a0a9-4db109dead15.png)

### 4단계

Resource Owner는 Client가 Resource Server에 있는 자신의 정보에 접근에 대한 동의를 구하는 창을 보고 동의를 하게 된다.

![스크린샷 2022-06-23 오전 10 08 25](https://user-images.githubusercontent.com/46097621/175186038-07e4487d-a119-4896-ad18-05f27285ed25.png)

즉 해당 서비스가 사용자의 Apple 로그인 정보에 대해 접근을 허락하는지 안하는지에 대해 결정하는 과정이다. 

이 과정에서 수락을 하지 않는다면 정보가 제공되지 않기 때문에 로그인은 할 수 없다.

### 5단계

만일 Resource Owner가 Client에게 Resource Server에 있는 자신의 정보에 접근을 허락하면

Resource Server는 Client에게 일련의 암호화된 코드를 제공하고 이 코드와 함께 해당 정보의 사용 등록을 했는지의 여부(1단계에서 받음)를 판단하는

Client ID와 Client Secret을 함께 보내 모든 것이 일치한다면 최종 접근 권한 부여의 암호인 Access Token을 발급하게 된다.

![스크린샷 2022-06-23 오전 10 15 31](https://user-images.githubusercontent.com/46097621/175186710-f9a9bbb6-39d8-448a-8622-f543c473dc80.png)

## 마무리 

이러한 Authorization의 과정을 걸쳐 Client는 Resource Server의 특정 정보에 대한 접근 권한을 얻게 되어 

해당 정보를 토대로 Resource Owner를 인증(Authentication)하여 Client의 서비스를 이용할 수 있게 한다.

이렇게 OAuth2.0을 사용하면 보다 편리하고 안전하게 여러 검증된 API를 사용할 수 있으며 사용자의 편의성도 높일 수 있다.

### 참고자료 

https://baked-corn.tistory.com/29

https://ios-development.tistory.com/65?category=894545