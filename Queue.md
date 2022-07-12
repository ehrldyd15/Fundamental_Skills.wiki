# Queue

## 1. Swift로 Queue 구현해보자

Swift는 Queue를 따로 지원하지 않는다.

    struct Queue<T> {
        private var queue: [T] = []
        
        public var count: Int {
            return queue.count
        }
        
        public var isEmpty: Bool {
            return queue.isEmpty
        }
        
        public mutating func enqueue(_ element: T) {
            queue.append(element)
        }
        
        public mutating func dequeue() -> T? {
            return isEmpty ? nil : queue.removeFirst()
        }
    }

구조체와 배열로 다음과 같이 만들 수 있고

    var myQueue = Queue<Int>()
    
    myQueue.enqueue(10)
    myQueue.dequeue()

위 처럼 사용한다.

하지만 위 방식은 효율적인 측면에서 볼때는 문제가 있을 수 있다.

배열에서 가장 마지막 element를 삭제하는 것은 맨 뒤에 자신만 삭제하면 되니까 `O(1)`로 문제가 되지 않는다.

그런데 Queue는 마지막이 아닌 처음 element를 삭제한다. 따라서 아래처럼 element가 하나씩 당겨지는 과정이 생긴다.

![스크린샷 2022-07-12 오전 9 24 23](https://user-images.githubusercontent.com/46097621/178380610-d77a73a2-842c-4b25-ab02-2bad3e221341.png)

![스크린샷 2022-07-12 오전 9 24 28](https://user-images.githubusercontent.com/46097621/178380614-71306982-531f-4123-9f65-acdf3594ef95.png)

즉 `O(n)`이 되는 것이다.

Queue의 특성 때문에 Head의 element를 삭제하는 dequeue의 작업에는 `오버헤드`가 발생한다. 

+는 배열특성으로 삭제 뿐만 아니라 추가할때도 비슷하다. append의 경우 `O(1)`, insert의 경우 `O(n)`

하지만 Queue에서 enqueue 작업은 늘 append이니 dequeue만 다뤄보자

## 2. Dequeue에 효율적인 Queue

1번에서 Queue에서 dequeue하는 작업에서 오버헤드가 발생했다면

dequeue시 배열을 앞당겨주는 작업을 최소화할 수 있다.

실제 배열의 Head를 삭제하는것이 아니라 현재 Head를 가리키고 있는 포인트를 변경시켜서

dequeue가 호출될 때마다 하던 배열의 삭제작업을 하지 않는 것이다.

대신 더 이상 필요없는 dequeue된 element는 nil로 만들어준다.

![스크린샷 2022-07-12 오전 9 55 12](https://user-images.githubusercontent.com/46097621/178385115-2314e67c-0a99-4b62-8f80-92c2d91f8259.png)

![스크린샷 2022-07-12 오전 9 55 49](https://user-images.githubusercontent.com/46097621/178385130-b7abe097-e5d8-4703-bca7-1105d5941900.png)

![스크린샷 2022-07-12 오전 9 55 51](https://user-images.githubusercontent.com/46097621/178385136-566ac3ca-125a-46ca-a67f-f0fac4e46937.png)

위와 같이 head라는 것을 두어 dequeue시 반환되어야 하는 element의 index를 들고있다가

dequeue가 불릴떄마다 element를 삭제하고, 나머지 element를 당겨오는 과정이 없기 때문에 오버헤드가 발생하지않고 `O(1)`이 될 수 있다.

만약 enqueue를 계속 할 수록, nil로 할당된 dequeue된 element를 언제까지 들고 있을 순 없으니까

적정한 때에 dequeue 된 element들을 remove하는 작업을 해준다.

(예제에서는 50개라 했지만 적당하게 queue의 1/4이 쌓였을 때 설정해도 될 것 같다.)

    struct Queue<T> {
        private var queue: [T?] = []
        private var head: Int = 0
        
        public var count: Int {
            return queue.count
        }
        
        public var isEmpty: Bool {
            return queue.isEmpty
        }
        
        public mutating func enqueue(_ element: T) {
            queue.append(element)
        }
        
        public mutating func dequeue() -> T? {
            guard head <= queue.count, let element = queue[head] else { return nil }
            queue[head] = nil
            head += 1
            
            if head > 50 {
                queue.removeFirst(head)
                head = 0
            }
            return element
        }
    }

위와 같은 방식으로 시간복잡도를 줄일 수 있다.

### 참고자료 

https://babbab2.tistory.com/84?category=908011