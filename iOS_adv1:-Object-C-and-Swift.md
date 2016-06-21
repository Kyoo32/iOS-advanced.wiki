#### 살펴볼 내용
표 |
---|
Improved Objective-c|
Persistence; Archiving and Copy|
Runtime dispatch|
Swift|

### Improved Objective-c
- Object-C는 긴 역사(?)만큼 많은 변화가 있었다
- ![screen shot 2016-06-20 at 14 29 08](https://cloud.githubusercontent.com/assets/7741862/16184072/17535b36-36f4-11e6-9db0-027c8acb144c.png)
- 위와 같은 내용 이외에, object literals, subscription, 명시적 소유권 이전이 추가되었다.

* Object literals
```objectc
///////////////////////////////////before
NSNumber *value = [NSNumber numberWithFloat: 123.45f];
NSArray *array = [NSArray arrayWithObjects: a, b, c, nil];
NSDictionary *dict = [NSDictionary dictionaryWithObjectsAndKeys:
 o1, k1, o2, k2, o3, k3, nil]; 

//////////////////////////////////after
NSNumber *value = @123.45f;
NSArray *array = @[a, b, c];
NSDictionary *dict = @{ k1 : o1, k2 : o2, k3 : o3 }; 
// compiler generates:
id objects[] = { o1, o2, o3 };
id keys[] = { k1, k2, k3 };
NSUInteger count = sizeof(objects) / sizeof(id);
NSDictionary *dict = [NSDictionary dictionaryWithObjects:objects forKeys:keys count:count];
```

* Boxed Expression literals
```objectc
//before
NSNumber *path = [NSString stringWithUTF8String: getenv("PATH");
//after
NSNumber *path = @( getenv("PATH") );
```

* Object Subscripting
```objectc
///////////////////////////////////before
Song *oldSong = [_songs objectAtIndex:idx];
 [_songs replaceObjectAtIndex:idx withObject:newSong]; 

id oldObject = [_storage objectForKey:key];
 [_storage setObject:object forKey:key]; 

//////////////////////////////////after
Song *oldSong = _songs[idx];
 _songs[idx] = newSong; 

id oldObject = _storage[key];
 _storage[key] = newObject; 
```

* 명시적인 소유권 이전
```objectc
///////////////////////////////////before
 NSArray *people = (__bridge_transfer NSArray *)
 ABAddressBookCopyPeopleWithName(addressBook,
 CFSTR("Appleseed")); 
//////////////////////////////////after
NSArray *people = CFBridgingRelease(
 ABAddressBookCopyPeopleWithName(addressBook,
 CFSTR("Appleseed"))); 
```

### Persistence; Archiving and Copy
- 데이터의 persistence는 아래와 같은 방법으로 보장할 수 있다.
- ![screen shot 2016-06-20 at 14 47 29](https://cloud.githubusercontent.com/assets/7741862/16184276/18b15eb8-36f6-11e6-9e83-09348b2bea8d.png)
- **[얕은복사와 깊은복사](https://github.com/Kyoo32/iOS-basic/wiki/iOS_basic4%3A-object-and-Memory-management)** 참조
- 얕은복사를 위해 NSCopying, 깊은복사를 위해 NSCoding 프로토콜을 각각 구현해야한다.
- Keyed Archiving을 위해 객체는 NSCoding 프로토콜을 반드시 구현해야 한다.
* NSCoding example
```objectc
- (void)encodeWithCoder:(NSCoder *)coder {
 [coder encodeObject:name forKey:@"name"];
 [coder encodeObject:nemesis forKey:@"nemesis"];
 [coder encodeInteger:model forKey:@"model"];
}
- (id)initWithCoder:(NSCoder *)coder {
 self = [super init];
 name = [[coder decodeObjectForKey:@"name"] copy];
 nemesis = [[coder decodeObjectForKey:@"nemesis"] retain];
 model = [coder decodeIntegerForKey:@"model"];
 return self;
}
```
- 직렬화는 객체만 저정할 수 있는 반면, 아카이빙은 모든 값을 저장할 수 있다.
    - 아카이빙은 루트 객체를 기준 아래 모든 객체트리를 저장하기 때문에 참조싸이클이 생기지 않는다.
    - interface builder, XIB파일이 아카이빙을 하는 대표적인 예이다.
    - [아카이빙](https://github.com/Kyoo32/iOS-basic/wiki/chapter38%3A-Archiving) 참조
    * array, dictionary의 writeToFile메소드는 스트링, 숫자 등만 엘리먼트가 될 수 있다. 대표적인 예는 info.plist

### Runtime dispatch
* Runtime 알아보기
    - ![screen shot 2016-06-20 at 15 03 36](https://cloud.githubusercontent.com/assets/7741862/16184599/9031cb88-36f8-11e6-83c3-ea39c4261065.png)
    - ![screen shot 2016-06-20 at 15 03 56](https://cloud.githubusercontent.com/assets/7741862/16184603/9731c988-36f8-11e6-9a1a-689aea1cbd04.png)
    - ![screen shot 2016-06-20 at 15 07 58](https://cloud.githubusercontent.com/assets/7741862/16184636/db806cd4-36f8-11e6-9f1c-95ec3a7a4a32.png)
    - 메소드 변화
        - ![screen shot 2016-06-20 at 15 03 43](https://cloud.githubusercontent.com/assets/7741862/16184671/3891cee0-36f9-11e6-9eb3-a2c07d242f0b.png)

* Dynamic dispatch method
    - 런타임 내에 코드를 조작하고 싶을 때 사용한다
    - ![screen shot 2016-06-20 at 15 12 36](https://cloud.githubusercontent.com/assets/7741862/16184702/7511014c-36f9-11e6-8ac5-2d3e0da75819.png)
    - ![screen shot 2016-06-20 at 15 12 42](https://cloud.githubusercontent.com/assets/7741862/16184703/765a0ff8-36f9-11e6-8ecf-e27f038a09b9.png)

### Swift
* 현재 기준 버전3 [Apple Swift3 Guide](https://developer.apple.com/library/prerelease/content/documentation/Swift/Conceptual/Swift_Programming_Language/index.html)
- objectC와 독립적으로 run될 수 있다.
    - ![screen shot 2016-06-20 at 15 16 20](https://cloud.githubusercontent.com/assets/7741862/16184774/05afb43c-36fa-11e6-8bf1-aa9a67d413f0.png)



