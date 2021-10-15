# About Tutorial
チュートリアルを作る作業がかなり難しく感じました。 機能を具現化するのが難しいより、どのように表現するのが良いかを決めるのが問題でした。 どうすれば使用者に情報を伝えることができるのか、たくさん考えました。

## チュートリアルの進行方向性
私はプレイ中に止まるチュートリアルよりも、リアルタイムで情報が与えられるチュートリアルのほうがいいチュートリアルだと思いました。 与えられた情報を基にリアルタイムでユーザがマネしてみることができたからです。 そこで私が考えた方法は、すべてゲームは進行状態であることを前提にしました。

## 1案 - 文字を浮かせる 
<img src="https://cdn3.f-cdn.com/contestentries/1172602/24326036/59fa5ed15a269_thumb900.jpg">
このゲームはSF風のゲームなので、ホログラムのように空間上にテキストを表示させるやり方がいいと思っていました。<br>
しかし実際に使ってみると、背景になる通路が銀色に光っていたので、とても分かりづらかったです。<br>
追加でテキストの後ろに背景をつけてテキストをよく見えるようにしてみましたがゲームの雰囲気を損ねて諦めました。<br>

## 2案 - GIFを用いた方法
<img src="https://user-images.githubusercontent.com/37619106/136647029-1f133ee9-f184-4b9e-8a53-a34c30774055.PNG"><br>
UE4の外部プラグインでGifを再生できるツールを発見しました。 このツールを利用してGifで例を示せばユーザーにより良い印象を与えることができると考えて、CSVファイルにアセットアドレスを入れて非同期ロードする試みをしました。 でも、私がGifについて忘れていたことがありました。 基本的にGifは容量が大きいです。 この大きいアセットを非同期ロードする場合、チュートリアルUIは出力されたが、Gifは画面に表示されない場合もありえます。<br>
決定的にこのプラグインによるエラーが深刻でした。 このプラグインを勉強せずに使用してしまったためのことです。 VSデバッガでメモリを追跡することはできませんが、Nullptrに接近してCrashを起こしました。 この短所たちによってこの方法も諦めました。

## 3案 - 簡単なテキストメッセージを作成
<img src="https://user-images.githubusercontent.com/37619106/136709836-77fec534-ea5d-4ec0-832b-740ad8455097.PNG">
簡単なテキストボックスを作成し、そこに必要なテキストを出力する方法です。<br>
簡単でありながら、私の意図したプレイ中にリアルタイムで情報を与えることが可能になりました。<br>
この方式の短所は私の美的感覚です。 どんな色に塗ればいいのか、見当がつきません。


## 作動原理
3回も変えましたが、作動する原理は変わりませんでした。<br>
<img src="https://user-images.githubusercontent.com/37619106/136710144-351975c3-52c0-4da8-9419-466ff4abc9f0.PNG"><br>
- チュートリアルメッセージはすべてCSVファイルに保存されました。

### TutorialNotify.h

```c++
UENUM(BlueprintType)
enum class ENotifyType :uint8 
{

	E_None=0 UMETA(DisplayName = "None"),
	E_AttackInput UMETA(DisplayName = "AttackInput"),
	E_ChargeAttack UMETA(DisplayName = "ChargeAttack"),
	E_Claymore UMETA(DisplayName = "Claymore"),
	E_FireBallTrap UMETA(DisplayName = "FireBallTrap")
    //Skip
}
	
UCLASS()
class ESCAPEGAME_API ATutorialNotify : public AActor
{
protected:
    UPROPERTY(BlueprintReadOnly, Category = "Data", meta = (AllowPrivateAccess = true))
	TMap<ENotifyType, FName> SetOfTypesOfNotifications;
	UPROPERTY(BlueprintReadWrite, EditInstanceOnly, Category = "Data", meta = (AllowPrivateAccess = true))
	ENotifyType NotifyType;
    UPROPERTY(BlueprintReadOnly, VisibleAnywhere, Category = "DataTable", meta = (AllowPrivateAccess = true))
	class UDataTable* DT_Tutorial;

};

```
メッセージの種類をenum で定義した後、Editor でどんなことを知らせるかを決めることができるようにしました。

### Tutorialnotify.cpp
```c++
void ATutorialNotify::OnOverlapBegin(AActor * OvelappedActor, AActor * OtherActor)
{
    auto Player = Cast<AEGPlayerCharacter>(OtherActor);
	if (!Player)return;

	auto Controller = Cast<AEGPlayerController>(Player->GetController());
	if (!Controller)return;
    Controller->ShowTutorialMessage((uint8)NotifyType);
}
```
PlayerのコントローラーにいるWidgetにどのようなメッセージを出力するのかを知らせます。

### EGPlayerController.cpp
```c++
void AEGPlayerController::ShowTutorialMessage(uint8 TutorialMessage)
{
	auto tempData = DT_Tutorial->FindRow<FTutorialDataTable>(FName(*FString::FormatAsNumber(TutorialMessage)), FString(""));
	if (!tempData)
	{
		EGLOG(Error, TEXT(" Data Load FAiled"));
		return;
	}
}
```
CSVで該当する情報を読み込み、WidgetのTEXTを修正します。


## 作成する際に難しかった点
2眼のGifを利用した方法で起きたバグを特定するのが一番困難でした。 VSデバッグでデバッグするとき、中断点がなくてもnullptrにアクセスした場合に中断される地点とCallstackによって追跡することができました。 しかしこの場合はその方法が通じませんでした。それで問題になるような点を捜すために消去法で除去しながらこのバグを捜さなければならなかったです。 お変な点は、PIEは問題ありませんがパッケージングをすると問題が生じた点です。 この点でもっと混乱して探し出すのに長い時間がかかりました。 この経験をもとに、よく知らないプラグインは使用する前に必ず内部コードをよく見なければならないという教訓を得ることができました。

---

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)