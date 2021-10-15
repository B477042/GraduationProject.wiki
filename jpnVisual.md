# About Visual

## Lighting

<img src="https://user-images.githubusercontent.com/37619106/136647031-cc9d6c4d-832b-41e6-80cc-3643301c59ee.PNG"><br>
- Ex) Stage1
ライトの複雑度を下げて、構造物をStationaryに設定してライティングに最適化しました。<br>
構造物をMovableに設定したものと違いは感じられませんが、性能向上に大いに役立ちました。<br>

## Material
マテリアルを作るのを勉強しているので私が直接作ったマテリアルは少なかったです。<br>
インターネットでReferneceを探してやってみて、どう制作すればいいのか考えるようになりました。<br>

## Post Process
 - UE4のセルシェーダーチュートリアルで作ったMaterialで外枠を表現しました。
 - 体力が落ちると画面がよく見えない効果を具現しました。<br>
 体力に対する情報をUIを通じて提供していますが、このような表現を通じてユーザーに情報を与える方法を考えて具現しました。 Postprocessを利用した方法がコストが高いので、コストを最小化するためにC++で制御しました。

### 具現
EGPostProcessVolume.cpp<br>

```c++
void AEGPostProcessVolume::SyncHpPercent(float ratio)
{
	float applyRatio = 1.0f - ratio;

	Settings.ColorGamma.W = FMath::Lerp<float, float>(DefaultColorGamma.W,MaxColorGamma.W,applyRatio);
	Settings.ColorContrast.W = FMath::Lerp<float, float>(DefaultColorContrast.W, MaxColorContrast.W, applyRatio);
	Settings.ColorSaturation.W = FMath::Lerp<float, float>(DefaultColorSaturation.W, MaxColorSaturation.W, applyRatio);
	Settings.GrainJitter = FMath::Lerp<float, float>(DefaultGrainJitter, MaxGrainJitter, applyRatio);
	Settings.GrainIntensity = FMath::Lerp<float, float>(DefaultGrainIntensity, MaxGrainIntensity, applyRatio);
	Settings.VignetteIntensity = FMath::Lerp<float, float>(DefaultVignettelIntensity, MaxVignetteIntensity, applyRatio);
}
```
PlayerのHp Ratioをデリーゲートで受け取った後、あらかじめ設定しておいた値の間がLerpによって変わる過程を表現しました。<br>

<br>
EGPlayerCharacter.cpp<br>

```c++

void AEGPlayerCharacter::BeginPlay()
{
    Stat->HPChangedDelegate.AddLambda([this]()->void {
		auto World = GetWorld();
		if (!World)
		{
			EGLOG(Error, TEXT("World is null"));
			return;
		}
		//現在のHPの割合をGameInstanceを通じてPostProcessに移し、攻撃を受ける効果を現してくれます。
		auto GameInstance = Cast<UEGGameInstance>(World->GetGameInstance());
		if (!GameInstance)return;

		if (GameInstance->GetPostProcessVolume().IsValid())
			GameInstance->GetPostProcessVolume()->SyncHpPercent(Stat->GetHPRatio());
	});
}
```

Lambda関数を通じてデリーゲートを作りました。



## 作成する際に難しかった点
一番難しかった点はマテリアルでした.<br>
私が頭の中で描いたイメージを表現する点が一番難しかったんです。 これを克服するために本とインターネットで資料を集めて真似しながらどうやって作るのか分析しようとしました。 でも、上手くいかなかったです。 美術的な感覚が不足していたせいか、時間が足りなかったのかよくわかりません。 これからもっと勉強して作りながら克服しようと思います。