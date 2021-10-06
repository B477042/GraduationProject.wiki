# About Inventory
 Inventory와 관련된 아이템들에 대한 구현 설명입니다.<br>
게임에서 아이템을 어떻게 저장할지에 대해 분석하고 구현해봤습니다.<br>
아이템 고유의 ID가 있어야 된다고 생각해서 FName Tag라는 변수를 선언했습니다.<br>
이 때 UE4의 Tag 시스템을 몰라서 같은 이름의 변수를 만들어버렸습니다. <br>
나중에 알게 되긴 했지만 그대로 사용하기로 했습니다.<br><br>
[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)
 ## 구현
 ### UComponent_Inventory.h
```c++
class ESCAPEGAME_API UComponent_Inventory : public UActorComponent
{
	UPROPERTY(EditAnywhere, Category = "Items")
		TMap<FName,  FItemDataInfo> Items;
}


USTRUCT(BlueprintType, meta = (ToolTip = "인벤토리에 저장되는 아이템에 대한 정보"))
struct  FItemDataInfo
{
	GENERATED_BODY()
	public:
	FItemDataInfo() { Item = nullptr; n_item = 0; }

private:
	//Sort of this item
	UPROPERTY(EditAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<AItemActor> Item;
	
	UPROPERTY(Transient, VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
		int n_item;
	
};

```
Inventory 내부에 아이템의 ID로 사용하는 FName Tag 변수를 이용하여 아이템 정보를 Map을 이용하여 저장하는 방식을 사용하였습니다.<br>
- Key 값의 아이템이 존재하면 FItemDataInfo의 갯수 값을 조절하도록 하였습니다. 
- Key 값의 아이템을 모두 사용했다면, TMap Items에서 제외 시키도록 하였습니다.
- Key 값의 아이템이 없다면, 새롭게 추가 되도록 하였습니다.
<br>
Item에 대한 정보를 얻기 위해 해당 Item을 Weak pointer로 접근하였습니다.<br>


### AItemActor.h
```c++
class ESCAPEGAME_API AItemActor : public AActor
{
public:
	//자식들에서 tag를 반드시 정의해줘야 된다. 
	 virtual  FName GetTag()PURE_VIRTUAL(AItemActor::GetTag,return TEXT("Default") ;);
protected:
	//이 아이템을 가지고 있는 엑터
	UPROPERTY(VisibleAnywhere)
		ACharacter* OwnerActor;
	//아이템을 Player가 주울 경우, 유효하지 않게 된다
	UPROPERTY(VisibleAnywhere)
		bool bIsItemVaild;

}
```
Item Actor들의 부모 클래스이기에 Pure virtual을 이용하여 Tag에 대한 부분을 반드시 만들게 하였습니다.<br>
Vaild하지 않는 아이템은 level에서 비활성화 시켰습니다.

 ## 구현시 어려웠던 점
Save & Load를 구현하기가 생각보다 어려웠습니다.<br>
FItemDataInfo의 구조상 아이템을 사용하기 위해서는 해당 아이템 중 하나를 가리키고 있어야 됐기 때문입니다.<br>
구조를 바꿔야 될지 고민하다가 아이템만 가리키고 있으면 되기에 Inventory에 있는 아이템 목록을 저장했습니다.<br>
그 후, Load 할 때 목록에 있는 아이템이면 스폰 시켜서 그 아이템을 가리키게 했습니다.<br>
비활성화 상태로 만들어두면 게임에 영향을 주지 않기 때문입니다.<br>
그리고 Item Actor에서 자신이 Player에게 주워진 적이 있으면 비활성화 상태로 Load되게 했습니다.<br>





## [Top](#About-Mini-Map)