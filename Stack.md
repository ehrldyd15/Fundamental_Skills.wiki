# Stack

Queue가 FIFO였다면 Stack은 `LIFO`이다. 

push, pop등이 있다. 

## 1. Swift로 Stack 구현해보자

Queue처럼 Stack 또한 구조체와 배열로 만들 수 있다.

    struct Stack<T> {
        private var stack: [T] = []
        
        public var count: Int {
            return stack.count
        }
        
        public var isEmpty: Bool {
            return stack.isEmpty
        }
        
        public mutating func push(_ element: T) {
            stack.append(element)
        }
        
        public mutating func pop() -> T? {
            return isEmpty ? nil : stack.popLast()
        }
    }

위 처럼 구현해주고

    var myStack = Stack<Int>()
    
    myStack.push(10)
    myStack.pop()

이렇게 사용하면 된다.

`LIFO`인 Stack의 경우 Queue와 달리 

늘 `마지막`에 element가 추가되고(append) 따라서 `O(1)`이고

![스크린샷 2022-07-12 오전 10 10 51](https://user-images.githubusercontent.com/46097621/178386504-0bd79bb2-aa13-40e9-9b6e-83fda393ebb1.png)

![스크린샷 2022-07-12 오전 10 11 05](https://user-images.githubusercontent.com/46097621/178386511-50eb56c0-5638-4144-8f34-515e175b9fb2.png)

늘 `마지막`에 element가 삭제되기 때문에(popList) 따라서 `O(1)`이 된다.

![스크린샷 2022-07-12 오전 10 11 39](https://user-images.githubusercontent.com/46097621/178386537-f668b346-0812-40fb-b740-b120e771b286.png)

![스크린샷 2022-07-12 오전 10 11 43](https://user-images.githubusercontent.com/46097621/178386545-7ccab1de-3788-48b4-94f0-4aefb368fc2d.png)

따라서 딱히 배열을 댕기고 움직이는 오버헤드가 발생하지 ㅇ낳는다.

게다가 removeLast와 동일한 함수인 popLast란 함수 자체를 Swift 배열에서 지원해준다.

따라서 Swift에서는 굳이 Stack을 만들어 사용하지 않아도 

배열 append, popLast만으로도 충분히 배열을 Stack처럼 사용 가능하다.

### 참고자료 

https://babbab2.tistory.com/85?category=908011