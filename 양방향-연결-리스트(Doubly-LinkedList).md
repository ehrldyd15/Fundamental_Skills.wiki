# 양방향 연결 리스트(Doubly LinkedList)

## 1. 양방향 연결 리스트란?

단방향 연결 리스트는 원하는 데이터를 search하기 위해서 `head부터 순회`해야하기 때문에 

찾고자 하는 데이터가 마지막에 있으면 모든 연결 리스트를 순회해야 한다. 이것은 매우 큰 단점이였다.

이를 보완한 것이 양방향 연결 리스트이다.

![스크린샷 2022-07-14 오전 8 43 49](https://user-images.githubusercontent.com/46097621/178855656-91c4d40d-67c1-405d-bc36-3bcb2c33ce35.png)

`가장 첫 노드`를 가리키는 head와 `가장 마지막 노드`를 가리키는 tail을 두고, 

이전 노드와 다음 노드 두 노드를 `모두 연결`하여 양방향에서 탐색이 가능하게 한것이 `양방향 연결 리스트`다.

## 2. 양방향 연결 리스트

양방향 연결 리스트의 경우 단방향 연결 리스트와 Node의 생김새가 다르다.

![스크린샷 2022-07-14 오전 9 01 44](https://user-images.githubusercontent.com/46097621/178857058-9cf691e5-9543-4a35-8674-d9f5ccb8e990.png)

당연하겠지만 이전 노드와 다음 노드를 모두 저장해야 하기 때문에 

`prev`에는 이전 노드의 주소값

`data`에는 데이터를 

`next`에는 다음 노드의 주소값을 저장한다.

### 2-1 Node 생성

클래스로 구현해보자

    class Node<T> {
        var prev: Node?
        var data: T?
        var next: Node?
        
        init(data: T?, prev: Node? = nil, next: Node? = nil) {
            self.prev = prev
            self.data = data
            self.next = next
        }
    }

DoublyLinkedList라는 클래스도 만들어보자

    class DoublyLinkedList<T: Equatable> {
        
    }

제네릭에 Equatable이란 프로토콜을 채택한 것은 노드 안의 데이터를 비교하기 위한 것이다.

### 2-2 head, tail

가장 처음과 마지막 노드를 가리키는 프로퍼티

양방향 연결 리스트는 head 뿐만 아니라, tail도 같이 가지고 있기 때문에

    class DoublyLinkedList<T: Equatable> {
        private var head: Node<T>?
        private var tail: Node<T>?
    }

각각의 프로퍼티를 추가해준다.

### 2-3 append(data:)

연결 리스트 맨 마지막에 노드 추가

![스크린샷 2022-07-14 오전 9 22 11](https://user-images.githubusercontent.com/46097621/178858992-1a423952-94c2-493a-ac30-49d114171bc3.png)

![스크린샷 2022-07-14 오전 9 22 18](https://user-images.githubusercontent.com/46097621/178858998-4064b8c2-5315-4927-aa5e-6c936cb791b0.png)

단방향 연결 리스트의 경우 head 부터 마지막 노드까지 찾은 후에 추가해줘야 하지만

양방향 연결 리스트의 경우 tail이란 마지막 노드를 알고 있기 때문에 그런 과정이 필요 없다.

    func append(data: T?) {
       // 연결 리스트가 빈 경우, Node를 생성 후 head, tail로 지정한다
       if head == nil || tail == nil {
           head = Node.init(data: data)
           tail = head
           
           return
       }
            
       let newNode = Node.init(data: data)
        
       tail?.next = newNode
       newNode.prev = tail
       tail = newNode
    }

이렇게 현재 tail의 next에다가 newNode를 시켜주고, 

newNoded의 prev를 현재 tail로 연결 시켜주고,

tail은 늘 마지막 노드를 가리켜야 하니 tail을 newNode로 바꿔준다.

(중간에 추가하는 insert의 경우 tail은 바꾸지 않고 prev만 신경쓰면 되는 부분이다.)

### 2-4 removeLast

연결 리스트의 맨 마지막 노드 삭제

![스크린샷 2022-07-14 오전 9 51 21](https://user-images.githubusercontent.com/46097621/178861479-d5d2984d-8153-43ac-94fc-64e731e43f3f.png)

![스크린샷 2022-07-14 오전 9 51 47](https://user-images.githubusercontent.com/46097621/178861492-02727cb1-c7aa-49ce-98f1-258c04f26713.png)

삭제할 노드의 바로 이전 노드의 next를 nil로 바꿔주고, tail의 위치를 같이 옮겨준다.

    func removeLast() {
        if head == nil || tail == nil { return }
        
        // head를 삭제하는 경우(연결 리스트에 노드가 1개밖에 없는 경우)
        if head?.next == nil {
            head = nil
            tail = nil
            
            return
        }
        
        tail?.prev?.next = tail?.next
        tail = tail?.prev
    }

추가적으로 현재 노드의 경우 클래스로 구현되어 있어서 참조만 끊어주면 ARC에 의하여 자동으로 메모리에서 해제된다.

### 2-5 searchNode(from)

data로 head에서부터 노드 찾기

양방향 연결 리스트를 쓰는 이유는 탐색이 head, tail 두 방향에서 가능하기 때문이다.

따라서 head에서부터 특정 데이터로 노드를 찾는 방법을 알아보자

![스크린샷 2022-07-14 오전 10 12 01](https://user-images.githubusercontent.com/46097621/178865154-f36acc05-9fa0-4344-8af0-6e13baae60ab.png)

특정 데이터가 `앞 쪽`에 위치하면 사용한다.

    func searchNode(from data: T?) -> Node<T>? {
        if head == nil || tail == nil { return nil }
        
        var node = head
        
        while node?.next != nil {
            if node?.data == data { break }
            node = node?.next
        }
        
        return node
    }

이 경우에는 단방향 연결 리스트와 다르지 않다.

### 2-5 searchNodeFromTail(from:)

data로 tail에서부터 노드를 찾아보자

![스크린샷 2022-07-14 오전 10 17 34](https://user-images.githubusercontent.com/46097621/178866545-ef8e0752-c69b-4a5c-9114-5f72372348c0.png)

    func searchNodeFromTail(from data: T?) -> Node<T>? {
        if head == nil || tail == nil { return nil }
        
        var node = tail
        
        while node?.prev != nil {
            if node?.data == data { break }
            node = node?.prev
        }
        
        return node
    }

head에서 찾는거랑 같은 코드이지만 시작점이 tail이란 것과 next가 아닌 prev로 거꾸로 찾는다는것이 차이점이다.

찾고자 하는 데이터가 연결 리스트의 `뒤 쪽`에 위치할때 사용한다.

### 참고자료

https://babbab2.tistory.com/87?category=908011

