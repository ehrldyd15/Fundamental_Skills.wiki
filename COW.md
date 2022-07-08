# COW

## COW란?

COW는 Copy-on-Write이다.

프로그래밍에서 복사를 할때 실제 원본이나 복사본이 수정되기 전까지는 복사를 하지 않고 원본 리소스를 공유한다.

원본이나 복사본이 수정될 경우 그때 복사를 한다.

Swift에서는 Collection Type을 복사해서 사용할때 발생한다.

(Array, Dictionary, Set 등)

예제를 통해 알아보자

    var array1: [Int] = [1, 2, 3, 4]

위와 같이 배열이 있다고 할 경우 메모리 상에는 

![스크린샷 2022-07-08 오후 3 27 42](https://user-images.githubusercontent.com/46097621/177930362-e981bf95-e69a-4a3f-9eca-1143784ace6f.png)

이런식으로 올라가게 된다.

이때, 

    var array1: [Int] = [1, 2, 3, 4]
    var array2: [Int] = array1

array2를 만들어 array1을 대입해보자 

참고로 Array는 `구조체`이다.

![스크린샷 2022-07-08 오후 3 28 56](https://user-images.githubusercontent.com/46097621/177930643-ccf1e435-71a4-4f94-9104-d7b461ae3f4d.png)

어쨌든 위처럼 대입하게 되면 array1에서 array2로 `값복사`가 일어났다는 것이다.

원래대로 라면

![스크린샷 2022-07-08 오후 3 30 52](https://user-images.githubusercontent.com/46097621/177930871-40584044-396f-4193-86ee-a2fbedbf4b95.png)

위처럼 array2가 새로운 메모리를 할당해서 array1의 값을 복사해서 가지고 있어야 한다.

그러나 COW를 쓰게되면 바로 복사를 하지 않는다.

![스크린샷 2022-07-08 오후 3 34 30](https://user-images.githubusercontent.com/46097621/177931310-10fee2a5-faa1-401e-9530-47e9b4c4d669.png)

위 그림처럼 array2가 array1을 참조하고있는 형태가 되어버린다.

그런데 원본인 array1이나 복사본인 array2 둘 중 하나를 아래처럼 수정 한다면?

    var array1: [Int] = [1, 2, 3, 4]
    var array2: [Int] = array1
    
    array1[0] = 1

이때 보로소 복사가 진행되어 array2의 값이 메모리에 할당된다.

![스크린샷 2022-07-08 오후 3 36 48](https://user-images.githubusercontent.com/46097621/177931816-6b374a11-f29b-4fb9-9082-049df6650101.png)

실제 코드로 실험을 해보면

![스크린샷 2022-07-08 오후 3 41 22](https://user-images.githubusercontent.com/46097621/177932413-7139baa6-8eb0-4c89-84e9-1a1355abce38.png)

수정 후 메모리 주소값이 바뀐것을 볼 수 있다.

## 왜 써야할까?

array1의 객체가 10000000개가 있다고 가정했을때 array2로 복사를 하면 메모리가 두배나 늘어날 것이다.

그러나 COW를 쓰면 값변경이 없다는 가정하에 효율적으로 메모리를 사용할 수 있기 때문이다.

## 한계?

첫 수정작업을 할떄는 COW 때문에 실행시간이 더 길어질 것 같다.

![스크린샷 2022-07-08 오후 3 44 29](https://user-images.githubusercontent.com/46097621/177933070-8633e7de-e9d8-40f3-b68d-3d8a07aebbc2.png)

위에서 확인 가능하겠지만

첫번째 수정때는 값복사를 실항하기 때문에 시간이 약간 더 걸리는 것을 볼 수 있다.

시간 단위는 ms라 아주 미세한 차이지만 데이터가 많아지면 상황이 달라질 수 있겠지만..... 

크게 영향을 미칠것 같지는 않다.

### 참고자료 

https://babbab2.tistory.com/18