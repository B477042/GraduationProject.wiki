# About Mini Map
초기에는 간단히 Scene을 캡쳐해서 얻은 Texture를 이용하였습니다.<br>
이렇게 만들면 빨리 만들 수는 있지만 재대로 된 표현을 못 했습니다.<br>
재대로 표현하기 위해서 월드의 적당한 높이에 Plane을 만들어서 그 Plane들을 Caputre 했습니다. <br>
그리고 Player의 높이 위치 정보를 시각적으로 전달하기 위해서 지형을 나타내는 Plane의 Opacity를 조절하기로 했습니다.<br>
하지만 이 연산을 Tick으로 처리하기에는 비용이 아까웠지만 Tick으로 표현할 수 밖에 없었습니다.<br>
해결책으로 Multi-Threading을 적용시켜 이 연산을 새로운 Thread에서 처리하게 만들었습니다.<br><br>

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)
## 구현
### MiniMapTileManager.h
```c++
class CalcMiniMapTileAsyncTask :public FNonAbandonableTask
{
	AMiniMapTileManager* Manager;
	const AActor* Player;

public:
	CalcMiniMapTileAsyncTask(AMiniMapTileManager* Manager, const AActor* Player)
	{
		this->Manager = Manager;
		this->Player = Player;
	}


	FORCEINLINE TStatId GetStatId() const
	{
		RETURN_QUICK_DECLARE_CYCLE_STAT(PrimeCalculationAsyncTask, STATGROUP_ThreadPoolAsyncTasks);
	}

	void DoWork();
};
```
Thread의 Factor로 Manager와 Player를 받았습니다.<br>

### MiniMapTileManager.cpp
```c++
void CalcMiniMapTileAsyncTask::DoWork()
{
	//Task Parameter Check 
	if (Manager && Player)
	{
		//#1 Set Opacity to 0
		Thread_CalcOpacity::SetAllOpacityToZero(Manager);
		
		Thread_CalcOpacity::CalcOpacityOfStruct(Manager, Player);
	}
}

void Thread_CalcOpacity::CalcOpacityOfStruct( AMiniMapTileManager* Manager, const AActor* Player)
{
	
	while (Player->IsValidLowLevel()&& UGameplayStatics::GetGameInstance(Manager))
	{
		
		Manager->CalculateStructsOpacity(Player->GetActorLocation());
		FPlatformProcess::Sleep(0.01);

	}
}

```
Manager와 Player가 유효한지 검사한 후, Opacity를 계산했습니다.



--- 
## 구현시 어려웠던 점
Multi-Threading을 적용 시키는 것이 가장 어려웠습니다. 시작부터 Thread의 동기화를 넣어야 하는지에 대해 깊게 생각하게 됐습니다.<br>
'구조물들에 대한 상호작용을 만들어두지 않아서 게임 중 파괴되는 문제가 없으니까 안 넣어도 되겠다'고 판단 했습니다.<br>
그 다음 문제는 Thread의 생성과 소멸 시점이 문제였습니다. Thread 내부에 while이나 for를 통해 무한 루프를 생성하고 종료 조건이 없을 경우, 게임이 종료되도 Editor에서 계속 돌아가는 문제를 확인 했었습니다. 이 Thread는 Player가 있어야 의미 있는 Thread라는 점이 떠올랐습니다.<br>
그래서 Player가 유효한 동안 Thread가 구동되게 만들었습니다.
<br><br>
Multi-Threading을 적용 시킨 후, 원하는대로 잘 구동되는 것을 확인하니 말로 표현을 잘 못 하겠지만 정말 좋았습니다.
<br>

## 구현시 집중 한 점
Multi-Threading에 초점을 맞췄습니다.

## [Top](#About-Mini-Map)