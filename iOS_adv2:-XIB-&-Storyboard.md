#### iOS UI 만드는 방법
table |
----|
XIB |
StoryBoard|
code|

### XIB
* XIB란
    - 인터페이스 빌더 리소스, 인터페이스 빌더 도큐먼트 파일이라고도 한다.
    - ![screen shot 2016-06-27 at 14 53 34](https://cloud.githubusercontent.com/assets/7741862/16370013/4c510fda-3c77-11e6-939d-835e7dbb4dd2.png)

* 다음과 같은 XML형식으로 저장된다.
    - ![screen shot 2016-06-27 at 14 53 43](https://cloud.githubusercontent.com/assets/7741862/16370014/4dc6a56e-3c77-11e6-89f7-fb827c315f6a.png)
* App bundle 내에서는 다음과 같은 방식으로 저장된다.
    - ![screen shot 2016-06-27 at 14 53 49](https://cloud.githubusercontent.com/assets/7741862/16370017/4fe836c8-3c77-11e6-9de5-4e6847f53402.png)
* XIB archiving
    - xib는 xml형태로 아카이빙한다.
    - unarchive는 nscoding protocol을 사용한다.
        - 실행순서 : initWithCoder -> awakeFromNib
        - Xib를 불러올 때는 OWNER를 반드시 지정해야 한다.
    - 코드로 조작할 때는 initWithFrame을 사용한다.
    - ![screen shot 2016-06-27 at 14 54 00](https://cloud.githubusercontent.com/assets/7741862/16370019/51fb8c80-3c77-11e6-9303-64c61f8ffe20.png)

* XIB 사용하기 <br />
1 NSBundle
```objectc
NSArray* nibObjects = [[NSBundle mainBundle] loadNibNamed:@“NXMyView" owner:self options:nil];
UIView *nibView = [nibObjects objectAtIndex:0];
```

2 UIViewController

```objectc
UIViewController *aViewController = [[UIViewController alloc] initWithNibName:@"NXMyView" bundle:nil];
[self.detailView addSubview:aViewController.view];
```
* XIB 장/단점
    - ![screen shot 2016-06-27 at 14 54 19](https://cloud.githubusercontent.com/assets/7741862/16370021/56dc8a56-3c77-11e6-99f9-3424726ca71d.png)

### Storyboard
* Storyboard란
    - xib와 달리 flow를 만들수 있다.
        - xib와 구성요소는 비슷하지만, xml형식이 다르다.
    - Scene과 Segue로 구성된다.
        - scene : 
        - ![screen shot 2016-06-27 at 14 54 57](https://cloud.githubusercontent.com/assets/7741862/16370025/620d7016-3c77-11e6-8840-aff6636cbf3b.png)
        - segue :
        - ![screen shot 2016-06-27 at 14 55 03](https://cloud.githubusercontent.com/assets/7741862/16370031/6758525c-3c77-11e6-9518-46d7482ab38d.png)
* XML
    - ![screen shot 2016-06-27 at 14 55 09](https://cloud.githubusercontent.com/assets/7741862/16370036/6db1f036-3c77-11e6-959e-c42a6fa1f107.png)
    - storyboard : ~cocoaTouch.Storyboard.XIB 
    - XIB : ~cocoaTouch.XIB
* App bundle 내 저장형태
    - ![screen shot 2016-06-27 at 14 55 20](https://cloud.githubusercontent.com/assets/7741862/16370039/71b0603c-3c77-11e6-8950-f9ae43680008.png)
* Storyboard archiving
    - ![screen shot 2016-06-27 at 14 55 26](https://cloud.githubusercontent.com/assets/7741862/16370045/79769232-3c77-11e6-942b-228c6ad9177b.png)
    - xib와 거의 유사하다
* Storyboard 사용하기
```objectc
//번들에서 특정 스토리보드 파일을 불러오는 경우
+ (UIStoryboard *)storyboardWithName:(NSString *)name
 bundle:(NSBundle *)storyboardBundleOrNil
//스토리보드 객체에서 시작 지점의 뷰 컨트롤러 객체 만들기
- (__kindofUIViewController *)instantiateInitialViewController
//스토리보드 객체에서 특정 이름의 뷰 컨트롤러 객체 만들기
- (__kindofUIViewController *)instantiateViewControllerWithIdentifier:
(NSString *)identifier
```
* Storyboard 장/단점
    - ![screen shot 2016-06-27 at 14 55 38](https://cloud.githubusercontent.com/assets/7741862/16370048/8798292a-3c77-11e6-9162-1b5247611524.png)


### UI by Code
- code로 구현되는 ui의 범위는 interface builder보다 훨씬 크다.
- 모든 UI 코드는 [애플 공식 문서](https://developer.apple.com/library/prerelease/content/samplecode/UICatalog/Introduction/Intro.html#//apple_ref/doc/uid/DTS40007710)에서 참조할 수 있다.

## 구현 방법 선택시 고려할 사항 
    - ![screen shot 2016-06-27 at 14 55 47](https://cloud.githubusercontent.com/assets/7741862/16370050/8c7634d2-3c77-11e6-933a-3347342c2d46.png)


