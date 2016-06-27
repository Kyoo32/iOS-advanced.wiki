#### key word
item table |
--- |
컴파일러를 활용한 상수정의|
열거형을 사용한 상태코드 정의|

### 컴파일러를 활용한 상수정의
코드내에서 특정 값을 반복적으로 사용해야 할 때가 있다. 이런 경우 값을 상수로 만든다. <br />
상수를 만드는 방법은 크게 전처리기를 사용하는 방식과 컴파일러를 활용하는 방식이 있다. <br />
- ![screen shot 2016-06-27 at 15 53 47](https://cloud.githubusercontent.com/assets/7741862/16371111/7386b3ea-3c7f-11e6-8cf6-086001a5bfbb.png)
- 전처리기 정의의 문제점
    - 타입에 대한 정보가 없다
    - 경고 없이 재정의 될 수 있다.
    - 애플리케이션 내 값의 일관성이 깨질 수 있다.
* 공개 범위에 따른 전역 변수
    - ![screen shot 2016-06-27 at 15 53 57](https://cloud.githubusercontent.com/assets/7741862/16371116/74a850c6-3c7f-11e6-884d-9f4c77f7f10b.png)
    - 구현파일에 static const를 이용하면 translation-unit-specific constant를 만들 수 있다.
        - 이런 상수는 전역 심벌 테이블에 공개되지 않는다.
        - 따라서 네임스페이스가 필요없다.
     - 헤더파일에 extern을 사용해 전역 변수를 선언할 수 있다.
        - 전역 심벌 테이블에 나타난다.
        - 네임스페이스를 사용해야 한다. 일반적으로 클래스 이름을 접두어로 붙이다.

### 열거형을 사용한 상태코드 정의
열거형은 상수값에 이름을 붙여주는 것이다. <br />
열거형을 사용하면 코드 가독성이 높아진다. 참조 대상도 읽기 쉬운 값이 된다.  <br />
- 열거형을 사용하여 상태 머신의 상태, 매서드 인자로 쓰이는 옵션, 에러 상태 코드 등을 정의할 수 있다.
* 열거형 선언
    - 예시
    - ![screen shot 2016-06-27 at 15 54 04](https://cloud.githubusercontent.com/assets/7741862/16371117/77ddf5f2-3c7f-11e6-84af-972acf3e464b.png)
    * 명시적 타입 선언은 NS_ENUM이나 NS_OPTIONS를 사용할 수 있다.
        - 이 매크로를 사용하면 컴파일러가 선택한 타입이 아닌 직접 선택한 타입이 사용된다.
        - ![screen shot 2016-06-27 at 15 54 12](https://cloud.githubusercontent.com/assets/7741862/16371120/7c0d5046-3c7f-11e6-8bec-0f9b7130b7ce.png)
* 열거형 타입이 여러가지 옵션을 가질 수 있다면 제곱크기로 정의하여, 비트연산을 사용한다.
    - ![screen shot 2016-06-27 at 15 54 21](https://cloud.githubusercontent.com/assets/7741862/16371128/80bd3c64-3c7f-11e6-98c4-de02c65bb3f0.png)
* Switch 문에서 사용할 수 있다.
    - ![screen shot 2016-06-27 at 15 54 27](https://cloud.githubusercontent.com/assets/7741862/16371129/83757610-3c7f-11e6-980e-dce501d67c6e.png)
    - default 문은 구현하지 않는 게 좋다.
       - 경고를 통해 모든 값을 다루지 않았을 때를 감지 할수 있다.



