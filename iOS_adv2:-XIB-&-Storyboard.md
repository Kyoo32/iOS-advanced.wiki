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
 


