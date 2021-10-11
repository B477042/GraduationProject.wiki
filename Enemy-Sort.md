# About Enemy Sort
Index<br>
- [1.EnemyCharacter](#1.EnemyCharacter)
- [2.Grunt](#2.Grunt)
- [3.Gunner](#3.Gunner)
- [4.Boss](#4.Boss)

---
## 1.EnemyCharacter
<img src="https://user-images.githubusercontent.com/37619106/136647025-a55994b8-ffc2-452e-97a0-fd18722ce8e1.PNG" width="800" height="600"><br>

- Enemy Character 계열 클래스의 부모 클래스입니다.
- Enemy Actor들의 공통적인 특성을 선언 했습니다.


### 구현
```c++
UCLASS()
class ESCAPEGAME_API AEnemyCharacter : public AGameCharacter
{
public:	
	virtual void Attack() PURE_VIRTUAL(AEnemyCharacter::Attack,);
}
```
Attack 함수를 PureVirtual로 선언해서 Abstract class로 만들었습니다. 

<br>

### 구현시 집중한 점
- Enemy Character들의 공통적인 특성이 될 점이 무엇이 있을지 생각했습니다.

---
## 2.Grunt
<img src ="https://static.wikia.nocookie.net/paragonthegame/images/4/44/Howitzer_Hardcase_skin.jpg/revision/latest/scale-to-width-down/1000?cb=20160826204912" width="800" height="600" ><br>

- 'Paragon'의 캐릭터 'Howitzer'를 이용해 만든 캐릭터입니다.
- 근접 공격만 할 수 있었지만 개선 작업을 통해 원거리 공격도 가능하게 되었습니다.
- CSV 파일로 5가지 타입을 작성했습니다. 각 타입에 따라 스텟이 달라지게 표현 했습니다. 
- AI Perception으로 청각을 추가했습니다. 
<br><br><br>

### 구현시 집중한 점
- 원거리 공격 알고리즘을 구현을 핵심으로 잡았습니다.<br>
나중에 슈팅 게임을 만들 때 사용할 수 있는 알고리즘을 만들고 싶었습니다.<br>
슈팅 게임에 대해 공부하던 중, Grunt에 Ray를 이용한 사격을 적용시키기로 하였습니다.<br>
<br><br><br>

#### AGurntCharacter::FireAttack()
<img src="https://user-images.githubusercontent.com/37619106/136736454-96404b31-ca11-44c1-b768-adf3853ff87e.png"><br>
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


 - 작업 효율을 개선하기 위해 무기를 C++ 기반을 만들고 BP로 Mesh만 설정하는 방법을 시도했습니다.
 - 비동기 로드를 통해 Gunner의 머테리얼을 불러오고 Weapon도 스폰 시켰습니다.
 - 비동기 로드를 위한 에셋의 주소를 ini 파일로 관리하였습니다.

### 구현시 집중한 점
 - Projectile을 이용한 슈팅의 구현을 집중 했습니다.<br>
  UE4의 Movement 대신 직접 Movement를 만들었습니다.
 - AWeaopn의 UCompoennt_Mag에서 Object pooling을 통해 Projectile을 관리했습니다.<br>
 Owner가 Destroy되면 AWeapon과 UComponent_Mag의 Projectile들이 함께 Destroy 되게 처리 했습니다.
 - Grunt와 다른 방법으로 발사를 구현했습니다. 표적을 중심으로 총알이 흩어지 듯이 날아가는 모습을 만들고 싶었습니다.<br>
 총구와 표적 사이의 거리 벡터를 구하고 그 값에 FireControl_DistanceOffset을 곱했습니다.<br>
 곱해서 나오느 결과 값에 구를 만들어 구 안의 임의의 지점을 조준 점으로 잡았습니다.<br>
 이렇게 하면 표적을 향해 높은 명중률을 보이면서 미세하게 다른 방향으로 날아가게 됩니다.

#### UComponent_Mag

```c++
//Projectile을 관리하기 위한 컴포넌트
//MaxCapacity만큼 TArray의 Size를 할당한 후, AGunnerBullet을 가리키는 방식입니다.
//BP로 만들어진 Weapon에서 Bullet의 클래스를 할당할 수 있게 하였습니다.
class ESCAPEGAME_API UComponent_Mag : public UActorComponent
{
	protected:
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
		TArray<TSoftObjectPtr<AGunnerBullet>> Mag;
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
		TSoftObjectPtr<AGunnerBullet> TopBullet;
	UPROPERTY(BlueprintReadWrite, EditAnywhere,  meta = (AllowPrivateAccess = true))
		TSubclassOf<AGunnerBullet>SpawnBulletClass;
	UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
	int idxBullet;
	UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
	int MaxCapacity;
}

// Onwer가 사라질 때 호출하게 만들었습니다.
// Bullet들을 Derefernce한 후 Destory를 호출했습니다.
void UComponent_Mag::ClearBullet()
{
	EGLOG(Error, TEXT("Clear Bullet"));
	if (Mag.Num() == 0)
	{
		return;
	}

	for (auto it : Mag)
	{
		if (it.IsValid())
		{
			it.Get()->Destroy();
			EGLOG(Log, TEXT("Destory"));
		}
	}
	Mag.Empty();
	TopBullet.Get();
}

```
#### AWeapon

```c++

// Owner인 Gunner의 BlackBoard의 Target의 Location을 받아옵니다
bool AWeapon::Attack(const FVector& TargetLocation)
{
	if (bIsEjcting)
	{
		return false;
	}

	FVector FireLocation = MainBody->GetSocketLocation(Name_Muzzle);
	
	FVector FireDirection = CalcFireDirection(TargetLocation); 
	
	FRotator FireRotation = CalcRotationForBullet(FireDirection);

	//Mag에 발사 정보를 보내줍니다
	Mag->FireBullet(FireLocation, FireRotation, FireDirection);
	bIsEjcting = true;
	Anim->SetIsFired(true);
	return true;
}

FVector AWeapon::CalcFireDirection(const FVector& TargetLocation)
{
	FVector Retval = TargetLocation;

	FVector MuzzleLocation = MainBody->GetSocketLocation(Name_Muzzle);

	//Muzzle to TargetLocation
	FVector DistanceVector = TargetLocation - MuzzleLocation;

	//Spread Sphere Center Location
	FVector SphereCenter = DistanceVector* FireControl_DistanceOffset;
	//조준 지점. 원의 위치에서 랜덤하게 한다
	FVector AimPoint;
	AimPoint.X = FMath::RandRange(SphereCenter.X - FireControl_Radius, SphereCenter.X + FireControl_Radius);
	AimPoint.Y = FMath::RandRange(SphereCenter.Y - FireControl_Radius, SphereCenter.Y + FireControl_Radius);
	AimPoint.Z = FMath::RandRange(SphereCenter.Z - FireControl_Radius, SphereCenter.Z + FireControl_Radius);

	AimPoint.Normalize();

	Retval = AimPoint;
	return Retval;
}

//Reference https://amored8701.tistory.com/132
//Cross
FRotator AWeapon::CalcRotationForBullet(const FVector& FireDirection)
{
	FRotator Retval = GetActorRotation();
	FVector FW = GetActorForwardVector();
	
 
	float Dot = FVector::DotProduct(FW, FireDirection);
	float Angle = FMath::Acos(Dot / (FW.Size() * FireDirection.Size()))*100;
	EGLOG(Warning, TEXT("Angle : %f"), Angle);
	FVector Cross = FVector::CrossProduct(FW,FireDirection);
	if(Cross.Z>0)
	{
		Retval.Yaw += Angle;
		return Retval;
	}

	Retval.Yaw += -Angle;
	
	return Retval;	
}

```

 ### 구현시 어려운 점
 총알을 진행 방향을 향해 회전 시키는 계산을 하는 과정이 어려웠습니다.<br>
 손으로 계산 했던 결과와 다른 결과 값이 나오면서 총알이 이상하게 회전 했습니다.<br>
 게임을 일시정지하고 Player와 Wepon의 좌표를 직접 계산 했지만 값이 서로 달랐습니다.<br>
 코드를 다시 살펴 본 결과, Weapon의 Rotation 값을 더하지 않았습니다.<br>

 이런 작은 실수가 시간을 뺏어가게 된다는 점을 느끼고 반성하게 됐습니다.<br>
 그리고 각도를 계산할 때 외적을 사용할 수 있다는 사실을 알게 됐습니다.


## 4.Boss
<img src="https://cdn1.epicgames.com/ue/product/Screenshot/GideonScreenshot5-1920x1080-360e4432815aa1b5ee7e0d4006d114e1.png?resize=1&w=1920" width ="800" height ="600"><br>
- 'Paragon'의 Gideon 에셋을 사용했습니다.
- 텔레포트 패턴을 중심으로 액션을 만드는 것에 집중을 했습니다. 

### 구현시 집중한 점

어떻게 하면 너무 어렵거나 너무 쉽지 않은 패턴을 구성할 수 있을지에 대한 부분을 중점으로 잡았습니다.


---

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)