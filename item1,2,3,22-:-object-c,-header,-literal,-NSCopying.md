#### Keyword
table|
---|
Messaging structure|
Forward Class Declaration|
Literal|
Property|
nonfragile ABI|
NSCopying Protocol|

### Messaging structure

* Object-c는 객체지향언어이지만 함수호출이 아닌 메시징 구조를 사용한다.
* 메세징 구조는 런타임이 실행할 코드를 정한다. (동적 바인딩)
    - lookup in polymorphism with a virtual table
* 이외 Object-c 특징
    - 객체의 메모리는 항상 스택이 아닌 힙공간에 할당된다.
    - 힙에 할당된 메모리는 런타임이 참초세기라는 메모리 관리 아키텍처를 이용해 관리한다.
    - c 구조체타입도 사용한다
        - Object-c 객체는 힙 메모리 할당/해체와 같은 부하를 수반한다.
        - 구조체타입은 비객체 타입만 사용하기 때무에 부하가 적다.

### Forward Class Declaration
```objectc
//in header file, use as below
@class "name";
//not
#import <name.h>
```
* 포워드 선언은 포함이 필요한 곳의 포함을 미루는 것이다.
* 포함 사슬이 이어지면 많은 헤더를 포함해야 한다. 컴파일 시간이 늘어날 수 있다.
* 포워드 선언을 사용하는 것은 서로를 참조하는 클래스 문제를 완화한다.
* 클래스가 사용하는 프로토콜 선언은 포워딩을 사용하면 안된다. 프로토콜의 메서드를 볼 수 있어야 하기 때문이다.


