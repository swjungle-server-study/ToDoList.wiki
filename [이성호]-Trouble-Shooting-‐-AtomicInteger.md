# AtomicInteger Trouble Shooting
이번 챕터1 과제인 In-Memory 구조의 DB를 제작하며 `Auto Increment`를 구현할 필요가 있었기에 해당전략을 Java에서 제공하는 `AtomicInteger`를 이용하여 해결하고자했다.

**사용 코드**
```java
@Repository
public class ToDoRepository {
    public AtomicInteger todoSeq = new AtomicInteger(1);
    ConcurrentHashMap<AtomicInteger,ToDo> todoDB = new ConcurrentHashMap<>();
    public ToDo createToDo(ToDo toDo){
        AtomicInteger currentSeq = todoSeq;

        todoDB.put(currentSeq,toDo);

        todoSeq.incrementAndGet();
        return todoDB.get(currentSeq);
    }
}
```

그렇기에 위에와 같은 구조로 AtomicInteger를 Key로 사용하는 ConcurrentHashMap 구조의 DB를 만들었다.

하지만 Map 자료구조의 특성상 Key가 중복되면 값이 덧씌워지게되고 AtomicInteger 또한 하나의 객체이기에 1개 이외의 ToDo Instance가 생성되지 않는 이슈가 발생하였다.

## 해결
```java
@Repository
public class ToDoRepository {
    public AtomicInteger todoSeq = new AtomicInteger(1);
    ConcurrentHashMap<Integer,ToDo> todoDB = new ConcurrentHashMap<>();
    public ToDo createToDo(ToDo toDo){
        Integer currentSeq = todoSeq.get();

        todoDB.put(currentSeq,toDo);

        todoSeq.incrementAndGet();
        return todoDB.get(currentSeq);
    }
}
```
그렇기에 Integer 값만을 꺼내어 AutoIncrement를 사용함과 동시에 Key의 유일성을 보장할 수 있었다.