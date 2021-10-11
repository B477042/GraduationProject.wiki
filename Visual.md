# About Visual

## Lighting

<img src="https://user-images.githubusercontent.com/37619106/136647031-cc9d6c4d-832b-41e6-80cc-3643301c59ee.PNG"><br>
- Ex) Stage1<br>
라이트 복잡도를 낮추고 구조물들을 Stationary로 설정하여 라이팅에 대한 최적화를 진행했습니다.<br>
구조물들을 Movable로 설정한 것과 차이가 느껴지지 않지만 성능 향상에 큰 도움이 됐습니다.<br>

## Material
Material을 만드는 것을 공부하고 있는 중이라 제가 직접 만든 Material은 적었습니다.<br>
인터넷에서 Refernece를 찾아서 따라 해보면서 어떻게 제작을 하면 좋을지 생각하게 됐습니다.<br>

## Post Process
 - UE4의 셀 쉐이더 튜토리얼을 통해 만든 Material로 외곽선을 표현 했습니다.
 - 체력이 줄어들면 화면이 잘 안 보이는 효과를 구현했습니다.<br>
 체력에 대한 정보를 UI를 통해 제공하고 있지만 이런 표현을 통해서 사용자에게 정보를 주는 방법을 생각하고 구현했습니다. Post process를 이용한 방법이 비용은 비싸기에 비용을 최소화 하기 위해서 C++로 제어를 했습니다.

### 구현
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
Player의 Hp ratio를 델리게이트를 통해 받은 후, 미리 설정해둔 값 사이를 Lerp를 통해 변하는 과정을 표현했습니다.<br>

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
		//현재 hp 비율을 GameInstance를 통해 postprocess로 넘겨줘서 피격효과가 나타나게 해준다.
		auto GameInstance = Cast<UEGGameInstance>(World->GetGameInstance());
		if (!GameInstance)return;

		if (GameInstance->GetPostProcessVolume().IsValid())
			GameInstance->GetPostProcessVolume()->SyncHpPercent(Stat->GetHPRatio());
	});
}
```

Lambda 함수를 통해 델리게이트를 만들었습니다.



## 구현시 어려웠던 점
가장 어려웠던 점은 Material이였습니다.<br>
제가 머릿 속에서 그린 이미지를 표현하는 점이 가장 어려웠습니다. 이를 극복하기 위해서 책과 인터넷에서 자료를 모아 따라하면서 어떻게 만드는 것인지 분석하려고 했습니다. 하지만, 잘 되지 않았습니다. 미술적인 감각이 부족하기 때문인지 시간이 부족했던 건지 잘 모르겠습니다. 앞으로 더 공부하고 만들어보면서 극복하려고 합니다.