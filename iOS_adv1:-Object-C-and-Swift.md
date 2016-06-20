#### 살펴볼 내용
표 |
---|
Improved Objective-c|
Persistence|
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

### Persistence
- 데이터의 persistence는 아래와 같은 방법으로 보장할 수 있다.
- ![screen shot 2016-06-20 at 14 47 29](https://cloud.githubusercontent.com/assets/7741862/16184276/18b15eb8-36f6-11e6-9e83-09348b2bea8d.png)
- **[얕은복사와 깊은복사](https://github.com/Kyoo32/iOS-basic/wiki/iOS_basic4%3A-object-and-Memory-management)** 참조


