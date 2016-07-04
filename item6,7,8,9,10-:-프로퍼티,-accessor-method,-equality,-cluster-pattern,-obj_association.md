### keyword

table|
---|
Property |
Equality|
Class Cluster pattern|
obj_association|

## Property

- 컴파일 시간에 오프셋을 계산하는 코드는 클래스 정의를 변경했을 때, 재컴파일 하기 전까지 깨진 상태일 수 있다. : incompatibility
- 오브젝트-c는 오프셋을 저장하고 있는 클래스 객체를 가진 특별 인스턴스 변수를 만들어 이 문제를 해결한다. : isa
    - 선언시 객체 크기를 shallow size라고 한다.
- @private을 쓰고 싶으면, 구현파일에 쓴다
- '_'는 local variable과 구분하기 위해 쓴다.
- readonly 속성이라도, 객체 내에서 직접접근하여 setting할 수 있다.
- @property attribute
    - pointer : assign / unsafe_unretained
    - object : strong / weak
- @property는 자동으로 accessor method를 만들어준다.


```objectc
@interface EOCPerson : NSObject {
@property NSString* firstName;
@property NSString* lastName;
@end


//accessor method
@interface EOCPerson : NSObject {
- (NSString*)firstName;
- (void)setFirstName(NSString*)firstName;
- (NSString*)lastName;
- (void)setLastName(NSString*)lastName;
@end
```
- @dynamic 키워드로 접근자 매소드 자동 생성을 막을 수 있다.
    - 최근에는 잘 쓰이지 않는다.
    - core data의 model type 선택시 사용할 수 있다.
- 인스턴스 변수에 접근하기 : 직접 or accessor method
    - 직접접근
       - 예) _name
    - accessor method(property) 사용
        - 예) self.name
    - 직접 접근 하는 방법은 메서드 호출을 사용하지 않기 때문에, 확실히 빠르다.
    - 직접 접근은 세터에 정의된 메모리 관리 시멘틱을 무시한다. 즉, 새로운 값은 리테인되고 이전 값은 릴리즈된다.
    - 직접접근은 key-value observing알람이 발생하지 않을 수 있다.
    - property는 디버깅이 상대적으로 쉽다.
    - **내부에서 인스턴스 변수를 읽을 때는 직접 접근하고, 쓸 때는 프로퍼티 이용하는 것을 권장한다.**


## Equality
- 참고 : [basic-wiki](https://github.com/Kyoo32/iOS-basic/wiki/iOS_basic4%3A-object-and-Memory-management)
- '=='는 identity비교
- 자신이 만든 클래스 동등비교는 반드시 구현해야 한다.
    - isEqual
        - (BOOL)isEqual:(id)object;
        - (NSUInteger)hash;
    - deep copy비교는 정확성을 높이지만, 성능 문제가 있다.
        - key를 지정하고, 이를 비교한다.
        - 상황과 제한에 따라 key를 잘 선택해야 한다.

## Class Cluster pattern
- 클래스 클러스터 패턴은 추상 기본 클래스 뒷편에 상세 구현을 숨길 수 있는 방법이다.
- 클러스터된 클래스를 사용하려면, 숨겨진 클래스가 많기 때문에, 상속보다 확장을 권장한다.
    - 확장방법
        - 카테고리 : extenson, 코드를 나눌 수 있다.
        - 프로토콜 : 메소드를 묶을 수 있다.
            - 스위프트는 protocol-oriented-programming 지향 
    - Factory pattern은 클래스 클러스터 생성하는 방법 중 하나이다.
- 대부분의 컬렉션 클래스는 클래스 클러스터이다.
    - 클래스 타입비교는 직접 구해 비교하기보다, 내성메소드를 사용해야 한다.
- 예시
    - ![screen shot 2016-07-04 at 15 10 51](https://cloud.githubusercontent.com/assets/7741862/16552143/8a806f9e-41f9-11e6-95d7-4baa8fd70a19.png)
- 클래스 클러스터를 만들 때 주의할 점
    - 하위 클래스는 클래스 클러스터의 추상 기본 클래스를 상속해야 한다.
    - 하위 클래스는 자신의 저장 공간을 정의해야 한다.
    - 하위 클래스는 상위 클래스의 문서에 정의된 메서드들을 재정의 해야 한다

## obj_association
- 식별 키를 사용해 객체에 추가 정보를 연관 짓는 것이다.
    - 여기서 키는 불투명 포인터(opaque pointer)로 다룬다.
    - 연관된 객체의 키는 identity까지 같아야 한다. 때문에 보통 키는 정적 전역 변수를 사용한다.
- 연관 객체의 메모리 관리 시멘틱을 지정할 수 있다. (storage policy)
    - ![screen shot 2016-07-04 at 15 19 09](https://cloud.githubusercontent.com/assets/7741862/16552287/b9d821e6-41fa-11e6-8752-71728a2fc6d6.png)
- 연관 객체는 관계 정의 부분이 없어, 리테인 순환을 발견하기 어렵다. 따라서 더 이상의 대안이 없을 때 사용하는 것이 좋다. 