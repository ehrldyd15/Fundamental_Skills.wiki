# 단방향 연결 리스트(LinkedList)

## 1. 배열과 연결 리스트

연결 리스트 또한 배열과 같이 데이터를 표현하는 자료구조 중 하나다.

배열과 연결 리스트는 서로의 장단점을 보완하고 있기 때문에 같이 공부하는것이 좋겠다.

### 1-1 배열의 특징

배열의 특징은 index를 이용하여 다음과 같이 한 메모리 공간 안에 데이터들이 나란히 저장되어 있다.

![스크린샷 2022-07-13 오전 8 35 08](https://user-images.githubusercontent.com/46097621/178615862-fac0101c-586e-4d62-b4a9-0021b38fc077.png)

따라서 메모리에 저장할 떄 index를 통해 데이터에 접근할 수 있고, index만 알고 있으면 값에 대한 접근이 매우 빠른 장점이 있다.

그러나 앞서 Queue를 공부하면서 봤듯이

배열의 경우, 마지막 index가 아닌 element를 삭제하거나 삽입할 경우 

element를 앞으로 하나씩 당겨서 `재배치`하는 작업 떄문에 `오버헤드`가 발생하는 단점이 있다.

### 1-2 연결 리스트의 특징

앞서 설명했듯이 연결 리스트는 배열의 단점을 보완해준다.

따라서 배열과 같이 순차적으로 데이터를 보관하는 것이 아니라 `각각 떨어진 공간에 존재하는 데이터를 연결`해 놓은 것이다.

![스크린샷 2022-07-13 오전 8 42 10](https://user-images.githubusercontent.com/46097621/178616501-79125a25-e6b3-4f8c-a29a-289310985b82.png)

위와 같이 원하는 떄에 메모리에 공간을 할당해서 쓰면 된다.

또한 배열처럼 중간 element를 삽입 및 삭제 시 `재배치에 발생하는 오버헤드도 발생하지 않는다.`

![스크린샷 2022-07-13 오전 9 01 02](https://user-images.githubusercontent.com/46097621/178618450-53a91945-e7aa-438b-8c20-37030177eb9f.png)

배열처럼 index로 접근하는 것이 아니기 떄문에

데이터에 접근하려면 첫 번째 데이터부터 원하는 데이터까지 (단방향 연결 리스트) `순차적`으로 찾아야 하기에 `접근 속도가 느리다.`

만약 데이터가 100개라면 100 번째 데이터에 접근하려면 100번 순회해야한다는 단점이 있다.

또한, 다음 대에터에 대한 연결 정보를 저장하는 `별도의 데이터 공간이 필요해서 저장 공간 효율이 좋지 않다.`

![스크린샷 2022-07-13 오전 9 05 27](https://user-images.githubusercontent.com/46097621/178619002-a594d154-1a91-4bd6-a7d6-1b2f43462556.png)

## 단방향 연결 리스트 사용법 

`연결 리스트는 연속되지 않은 메모리에 저장된 데이터들을 연결시켜 놓은 것` 이라고 했다.

이때 `다음 순서 데이터의 주소값`을 가지고 있어야 한다.

따라서 아래와 같은 구조를 가지고 있다.

![스크린샷 2022-07-13 오전 9 07 58](https://user-images.githubusercontent.com/46097621/178619784-9f5cf8fd-eee3-4524-8b53-5c7d481ed151.png)

`data`는 데이터를 저장하는 것이고, 

`next`는 다음 데이터의 주소값을 저장한다. 

위와 같은 모양을 `노드(Node)`라고 부른다.

따라서 연결 리스트는 이 노드들이 연결되어 이루어진 자료 구조인 것이다.

### 2-1 Node를 생성

    class Node<T> {
        var data: T?
        var next: Node?
        
        init(data: T?, next: Node? = nil) {
            self.data = data
            self.next = next
        }
    }

위 처럼 구현하면 되고, 데이터를 저장할 때 배열의 element가 아니라 이 Node를 생성해서 연결해주면 되는 것이다.

하지만 노드를 매번 생성할 수 없으니 이를 관리해주는 

    class LinkedList<T> {

    }

LinkedList를 만들어 보자

### 2-2 head

`가장 첫 노드`를 가리키는 프로퍼티다.

1-2에서 설명했듯이 특정 데이터에 접근하려면 첫 번째 노드부터 순차적으로 접근해야 하기 때문에 

![스크린샷 2022-07-13 오전 9 01 02](https://user-images.githubusercontent.com/46097621/178618450-53a91945-e7aa-438b-8c20-37030177eb9f.png)

3이란 data를 가지고 있는 노드가 head가 된다.

    class LinkedList<T> {
        private var head: Node<T>?
    }

따라서 위와 같이 첫 번째 노드를 가리킬 head 프로퍼티를 추가해준다.

### 2-3 append(data:) 

연결 리스트 맨 마지막에 노드를 추가

![스크린샷 2022-07-13 오전 9 19 56](https://user-images.githubusercontent.com/46097621/178622510-8fb5c556-c8f7-4a7c-88bd-10bbd82f6d72.png)

![스크린샷 2022-07-13 오전 9 19 00](https://user-images.githubusercontent.com/46097621/178622446-bde4f6ff-9853-48c3-94e3-c536269e088e.png)

append의 경우 연결리스트의 `가장 마지막 노드`를 찾아내어 그 뒤에 추가해주면 되는데

노드의 가장 마지막을 찾아내는 방법은 `head 노드부터 순회`하며 `node.next가 nil`인 경우를 찾으면 된다. 

(당연하겠지만 가장 마지막 노드는 다음 연결 대상이 없기 때문이다.)

    func append(data: T?) {
        // head가 없는 경우 Node를 생성 후 head로 지정해준다
        if head == nil {
            head = Node(data: data)
            
            return
        }
        
        var node = head
        
        while node?.next != nil {
            node = node?.next
        }
        
        node?.next = Node(data: data)
    }

### 2-4 insert(data:at)

연결 리스트 중간에 노드 추가

![스크린샷 2022-07-13 오전 9 25 39](https://user-images.githubusercontent.com/46097621/178623014-4ec9ed82-b984-4026-951e-446cb740166a.png)

![스크린샷 2022-07-13 오전 9 25 43](https://user-images.githubusercontent.com/46097621/178623022-d7af15e2-5bb1-4b96-84c3-3ebbf1592798.png)

연결 리스트는 중간에 노드를 추가할 수 있지만 배열과 달리 index가 없기 때문에 

index로 추가하고 싶다면 추가 및 삭제를 직접 구현해주어야 한다는 단점이 있다.

    func insert(data: T?, at index: Int) {
        // head가 없는 경우 Node를 생성 후 head로 지정한다
        if head == nil {
            head = Node(data: data)
            
            return
        }
        
        var node = head
        
        for _ in 0..<(index - 1) {
            if node?.next == nil { break }
            node = node?.next
        }
        
        let nextNode = node?.next
        
        node?.next = Node(data: data)
        node?.next?.next = nextNode
    }

### 2-5 removeLast:

연결 리스트 맨 마지막 노드 삭제

![스크린샷 2022-07-13 오전 9 32 08](https://user-images.githubusercontent.com/46097621/178623543-3fe2576f-2a8e-46b2-a2eb-7aefcef13268.png)

![스크린샷 2022-07-13 오전 9 32 12](https://user-images.githubusercontent.com/46097621/178623553-dd21f4aa-c991-4904-a779-c5bf51960671.png)

삭제할 노드 `바로 이전 노드의 next`를 `nil`로 바꿔준다.

    func removeLast() {
        if head == nil { return }
        
        // head를 삭제하는 경우
        if head?.next == nil {
            head = nil
            
            return
        }
        
        var node = head
        
        while node?.next?.next != nil {
            node = node?.next
        }
        
        node?.next = node?.next?.next
    }

nil이 아닌 삭제할 node.next를 지정하는 이유는 어차피 맨 마지막 노드의 next는 nil이다.

### 2-6 remove(at:)

연결 리스트 중간 노드 삭제

![스크린샷 2022-07-13 오전 9 37 11](https://user-images.githubusercontent.com/46097621/178623951-d3629a01-d2f8-4ee8-886e-646b9d7acd29.png)

![스크린샷 2022-07-13 오전 9 37 16](https://user-images.githubusercontent.com/46097621/178623959-17c8d717-3f16-441f-9c73-ee3028e74b93.png)

간단하게 생각하면 삭제할 노드의 `이전 노드의 next`를 

`삭제할 노드의 next`로 바꿔주면 된다.

    func remove(at index: Int) {
        if head == nil { return }
        
        // head를 삭제하는 경우
        if index == 0 || head?.next == nil {
            head = head?.next
            
            return
        }
        
        var node = head
        
        for _ in 0..<(index - 1) {
            if node?.next?.next == nil { break }
            node = node?.next
        }
        
        node?.next = node?.next?.next
    }

### 2-7 searchNode(from:)

data로 노드 찾기

![스크린샷 2022-07-13 오전 9 42 05](https://user-images.githubusercontent.com/46097621/178624401-586c0cef-c441-4dd2-882d-2e71c60c045e.png)

노드에 저장된 데이터를 검색해서 해당 노드를 반환하는 기능을 만들어보자

head에서 부터 순차적으로 찾아야 한다.

    func searchNode(from data: T?) -> Node<T>? {
        if head == nil { return nil }
        
        var node = head
        
        while node?.next != nil {
            if node?.data == data { break; }
            node = node?.next
        }
        
        return node
    }

그러나 이렇게 하면 

![스크린샷 2022-07-13 오전 9 45 55](https://user-images.githubusercontent.com/46097621/178624650-b13b68e4-915b-4589-91f3-8256e5b39997.png)

에러가 발생한다.

node?.data와 data의 비교에서 둘다 제네릭으로 선언되어 있어서 `런터임 전까지는 자료형을 모르기 때문`이다.

따라서 Equatable이란 프로토콜이 채택되지 않은 자료형일 수 있기 때문에 비교가 불가능하다고 하는 것이다.

![스크린샷 2022-07-13 오전 9 47 54](https://user-images.githubusercontent.com/46097621/178624810-e1e96bb1-1e2e-4a45-94fc-02473ab9442c.png)

따라서 이렇게 Equatable 프로토콜을 채택해준다.

## 3. 단방향 연결 리스트를 보완

단방향 연결 리스트의 최대 단점은 탑색이다.

100000개의 노드가 있을때 매번 순차적으로 탐색하기에는 무리가 있다. 

이러한 점을 보완하는게 `양방향 연결 리스트`다.

### 참고자료 

https://babbab2.tistory.com/86?category=908011