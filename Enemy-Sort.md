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

<br><br><br>

---
## 2.Grunt
<img src ="https://static.wikia.nocookie.net/paragonthegame/images/4/44/Howitzer_Hardcase_skin.jpg/revision/latest/scale-to-width-down/1000?cb=20160826204912" width="800" height="600" >
<br>
 - 'Paragon'의 캐릭터 'Howitzer'를 이용해 만든 캐릭터입니다.
 - 근접 공격만 할 수 있었지만 개선 작업을 통해 원거리 공격도 가능하게 되었습니다.
 - CSV 파일로 5가지 타입을 작성했습니다. 각 타입에 따라 스텟이 달라지게 표현 했습니다. 
 - 
<br><br><br>

### 구현시 집중한 점
 - 원거리 공격 알고리즘을 구현을 핵심으로 잡았습니다.<br>
후에 슈팅 게임을 만들 때 사용할 수 있는 알고리즘을 만들고 싶었습니다.<br>
슈팅 게임에 대해 공부하던 중, Grunt에 Ray를 이용한 사격을 적용시키기로 하였습니다.<br>
<br><br><br>

#### AGurntCharacter::FireAttack()
<구상할 때 만든 그림><br>
슈팅 게임을 플레이할 때 느꼈던 감과 '배틀필드4'에 대한 DICE의 발표에서 들었던 말을 조합했습니다.<br>
조준을 한 지점으로 총알이 날아가는 방식이 아니라, 그 지점을 중심으로 임의의 범위만큼 총알이 흩어진다는 말이였습니다.<br>
Grunt는 발사하기 전에 Target을 향해 몸을 돌립니다.<br>
총구를 시작점으로 Grunt의 전방 DistOffset 지점에 구를 생성합니다.<br>
구 안의 임의의 점과 총구를 이어주는 직선을 Range만큼 그려줍니다.<br>
그 라인에 제일 먼저 충돌한 지점에 이펙트를 표시해주고 Player면 데미지를 입힙니다.<br>
<br>
<br>

 ```c++
void AGruntCharacter::FireAttack()
{
    //발사 파티클의 위치
	FVector PosPSPlay = GetMesh()->GetSocketLocation(SockFirePointR);
	//발사 파티클의 회전 값
	FRotator RotPSPlay = GetActorRotation();

	// 발사 지점에서 구까지 거리 
	float DistOffset = 30.0f;
	//유효 사정거리
	float Range = 3000.0f;
	//구의 반지름
	float Radius = 200.0f;
	//구의 중심 위치
	FVector Center = PosPSPlay + (GetActorForwardVector() * DistOffset);
	//조준 지점. 구의 위치에서 랜덤하게 한다
	FVector AimPoint;
	AimPoint.X = FMath::RandRange(Center.X - Radius, Center.X + Radius);
	AimPoint.Y = FMath::RandRange(Center.Y - Radius, Center.Y + Radius);
	AimPoint.Z = FMath::RandRange(Center.Z - Radius, Center.Z + Radius);

	//Ray의 끝지점
	FVector EndPoint= AimPoint + (GetActorForwardVector() * Range);
	FHitResult HitResult;
    
}
 ```
<br><br><br>



---
## 3.Gunner
<img src ="https://cdn1.epicgames.com/ue/product/Screenshot/screen01-1920x1080-2c2dbb30d2f739a4e3aeea8dc8934a2f.jpg?resize=1&w=1920" width="800" height="600"><br>
---

## 4.Boss


---

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)