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
    - 런타임은 운영체제 레이어 위에 있는 레이어로, 시스템 콜을 담당한다.
    - lookup in polymorphism with a virtual table
    - 프로그램을 바꾸지 않고, 동작을 유연하게 바꿀 수 있게 해준다.
    - ![screen shot 2016-06-27 at 15 24 07](https://cloud.githubusercontent.com/assets/7741862/16370507/4806b6ce-3c7b-11e6-8566-57565ea849a7.png)
* 이외 Object-c 특징
    - 객체의 메모리는 항상 스택이 아닌 힙공간에 할당된다.
    * **Swift**는 24바이트 이하 변수는 stack에, 24바이트 초과 변수는 힙에 생기는 특징이 있다.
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
- 예시
    - ![screen shot 2016-06-27 at 15 23 50](https://cloud.githubusercontent.com/assets/7741862/16370506/46bb0590-3c7b-11e6-9b57-a47955467550.png)
* 포워드 선언은 포함이 필요한 곳의 포함을 미루는 것이다.
* 포함 사슬이 이어지면 많은 헤더를 포함해야 한다. 컴파일 시간이 늘어날 수 있다.
* 포워드 선언을 사용하는 것은 서로를 참조하는 클래스 문제를 완화한다.
* 클래스가 사용하는 프로토콜 선언은 포워딩을 사용하면 안된다. 프로토콜의 메서드를 볼 수 있어야 하기 때문이다.

### Literal
리터럴 문법은 객체를 간단하게 생성할 수 있게 한다.
* 숫자, 문자열, 배열, 딕셔너리, 표현식 리터럴문법이 존재한다.
* 배열과 딕셔너리의 객체 요소는 문자열을 제외하고 Foundation 프래임워크의 클래스여야 한다.
* nsstring은 대부분 데이터 영역에 생성된다. 다른 객체는 전역변수처럼 쓰인다. 
```objectc
//숫자
NSNumber *intNumber = @1;
NSNumber *floatNumber = @2.5f;

//문자
NSNumber *charNumber =@'a';

//문자열
NSString *someString = @"Effective Objective-c 2.0";

//배열
NSArray *array = @[object1, object2, object3];
array[1]// object2 (subscripting)

//딕셔너리
NSDictionary *personDic = @{@"firstname" :@"Matt", @"lastname" : @"Burak", @"age" : @28 };
personDic[@"firstname"] // @"Matt" (subscripting)
``` 
* 배열과 딕셔너리 생성시, 메서드와 다르게 리터럴문법은 생성하려는 객체 중 단 하나라도 nil이면 예외를 던진다. 따라서 좀 더 안전하다고 할 수 있다.

### Property 
프로퍼티는 객체의 데이털를 캡슐화하는 방법을 제공한다.
- 컴파일러가 접근자 메서드(accessor method) 자동 생성
    - 원하지 않는다면 @dynamic 키워드 입력
* Property 속성
    - 원자성
        - nonatomic / atomic
        - iOS는 nonatomic을 권장
    - 읽기/쓰기
    - 메모리 관리 semantics
        - 인스턴트변수의 프로퍼티는 시멘틱을 가지고 있어야 한다.

### nonfragile ABI
특별한 인스턴스 변수가 메모리 오프셋을 가지고 있는 클래스 객체를 가진다.<br />
런타임에 오프셋을 찾는다.<br />
따라서 클래스 정의가 바뀌어도 오프셋 불일치가 일어나지 않는다.<br />
또한 런타임 중 클래스에 인스턴스 변수를 추가할 수 있다.<br />

### NSCopying Protocol
* 기본적으로 얕은복사
* 객체를 복사할 필요가 있으면 NSCopying protocol을 구현 
    - copyWithZone:
* 객체가 가변, 불변 둘 다 될 수 있으면, NSCopying과 함께 NSMutableCopying도 구현한다.
* 깊은 복사는 따로 메소드를 만든다. 

