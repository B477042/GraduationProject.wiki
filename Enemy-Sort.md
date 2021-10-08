# About Enemy Sort
Index<br>
- [1.EnemyCharacter](#1.EnemyCharacter)
- [2.Grunt](#2.Grunt)
- [3.Gunner](#3.Gunner)
- [4.Boss](#4.Boss)

---
## 1.EnemyCharacter
Enemy Character 계열 클래스의 부모 클래스입니다.<br>

### 구현
```c++
```
Attack 함수를 PureVirtual로 선언해서 Abstract class로 만들었습니다. 

---
## 2.Grunt
<img src ="https://static.wikia.nocookie.net/paragonthegame/images/4/44/Howitzer_Hardcase_skin.jpg/revision/latest/scale-to-width-down/1000?cb=20160826204912" width="800" height="600" >
<br>
'Paragon'의 캐릭터 'Howitzer'를 이용해 만든 캐릭터입니다.<br>
근접 공격만 할 수 있었지만 개선 작업을 통해 원거리 공격도 가능하게 되었습니다.<br>

### 구현시 집중한 점
- 원거리 공격 알고리즘을 구현을 핵심으로 잡았습니다.<br>
후에 슈팅 게임을 만들 때 사용할 수 있는 알고리즘을 만들고 싶었습니다.<br>
슈팅 게임에 대해 공부하던 중, Grunt에 Lay를 이용한 사격을 적용시키기로 하였습니다.<br>
#### AGurntCharacter::
<구상할 때 만든 그림>

 ```c++

 ```


### 어려웠던 점
- 


---
## 3.Gunner
<img src ="https://cdn1.epicgames.com/ue/product/Screenshot/screen01-1920x1080-2c2dbb30d2f739a4e3aeea8dc8934a2f.jpg?resize=1&w=1920" width="800" height="600"><br>
---

## 4.Boss


---

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)