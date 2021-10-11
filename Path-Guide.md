# About Path Guide
<img src="https://user-images.githubusercontent.com/37619106/136732126-55dc16a6-78a6-42f7-9491-16821b0040f6.PNG"><br>
Player의 게임 진행에 도움이 되도록 추가했습니다.

## 구현
Node들을 Tree형태로 구성한 후, 그 속에서 Astar를 적용한다면 길을 안내할 수 있을지 궁금해서 Tree와 Astar를 조합한 형태를 띄고 있습니다.<br>
## AstarFinder.h

```c++
UCLASS()
class ESCAPEGAME_API AAStarFinder : public AActor
{
//방문해야될 노드
	//UPROPERTY(Transient)
	TQueue<TWeakObjectPtr<AAstarNode>>ToVisitNodes;

	//Goal Node in map
	UPROPERTY(Transient, EditInstanceOnly, meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<AAstarNode> GoalNode;

	//CardKey Node
	TWeakObjectPtr<AAstarNode>KeyNode;
	
	UPROPERTY(Transient, meta = (DisplayName = "Nodes"))
		TArray< TWeakObjectPtr<AAstarNode>>AllNodes;
}

```
초기엔 UE4의 Singleton class로 설정해서 활용했습니다. 하지만, Singleton class의 특성상 계속 에디터와 게임에 존재하기 때문에 목적에 맞지 않아서 Actor 형태로 다시 만들었습니다.<br>
AAstarNode들을 AllNodes라는 배열에 Weak Pointer 형태로 담아뒀습니다.<br>
경로를 찾은 노드를 Goal 혹은 Key 멤버 변수 값으로 지정했습니다.<br>


## AstarFinder.cpp

```c++

void AAStarFinder::PathFind(AAstarNode * Start,EPathTarget Mode)
{
	if (!Start)
	{
		EGLOG(Error, TEXT("Start is nullptr"));
		return;
	}

	ToVisitNodes.Empty();
	ToVisitNodes.Enqueue(Start);
		switch (Mode)
		{
		case EPathTarget::Key:
			KeyFind(Start, KeyNode.Get());
			break;
		case EPathTarget::Gate:
			GoalFind(Start, GoalNode.Get());
			break;
		default:
			break;
		}


}

void AAStarFinder::GoalFind(AAstarNode * Start, AAstarNode * Goal)
{

if (!Start)
	{
		EGLOG(Error, TEXT("Nullptr"));
		return;
	}
	if (!Goal)
	{
		EGLOG(Error, TEXT("Nullptr"));
		return;
	}




```

<br>
경로의 탐색 기능으로 Goal과 Key를 찾는 기능을 제공하고 있습니다. 둘의 알고리즘은 같고 찾는 대상만 다른 함수입니다.

```c++


	TWeakObjectPtr<AAstarNode> PopedNode;
	int i = 0;


	//방문해야될 노드가 비워질 때까지
	while (!ToVisitNodes.IsEmpty())
	{
	
		i++;

		//Queue에서 하나를 꺼낸다
		ToVisitNodes.Dequeue(PopedNode);

		if (!PopedNode.IsValid())
		{
			EGLOG(Error, TEXT("PopedNode is invalid"));
			return;
		}

		//EGLOG(Warning, TEXT("Current Node : %s"), *PopedNode->GetName());
		//노드의 방문을 마친다
		PopedNode->VisitNode();

		//꺼낸 노드가 Goal과 위치가 같다면 
		if (PopedNode->GetActorLocation() == Goal->GetActorLocation())
		{
			//GoalNode를 설정해주고 ToVisiteNode를 비워준다
		//	EGLOG(Error, TEXT("Goal Find! : %s"), *PopedNode->GetName());
			GoalNode = PopedNode.Get();
			ToVisitNodes.Empty();
			break;
		}

```
<br>
while 루프의 조건으로 ToVisitNodes가 비워질 때까지 반복되게 했습니다.그리고 Queue에 담긴 순서대로 노드들을 검사했습니다.<br>
노드를 꺼낸 직후 노드에 방문한 노드임을 표시했습니다. Goal 노드를 찾는 작업이기에 여기서는 Goal 노드인지 검사를 진행했습니다.<br>

```c++

		//인근노드들의 주변 노드들이 있다면
		if (PopedNode->NearNodes.GetData() != nullptr)
			//인근 노드들의 값을 계산한다
		{
			for (auto it : PopedNode->NearNodes)
			{
				//유효하지 않다면 넘어간다
				if (!it.IsValid())continue;
				//방문했던 노드면 넘어간다.
				if (it->IsVisitedNode())continue;

				it->CalcFCount(Start->GetActorLocation(), Goal->GetActorLocation());
				
			
			}

			//꺼낸 노드의 주변 노드들의 이전 노드를 꺼낸 노드로 설정해준다. 
			PopedNode->SetNearNodesPrevAsMe();
					
		
			//fcount 순으로 정렬
			for (int k = 0; k < PopedNode->NearNodes.Num();++k)
			{
				for (int j = k+1 ; j < PopedNode->NearNodes.Num()-1; ++j)
				{
					//비교전 유효성 검사
					if (!PopedNode->NearNodes[k].IsValid() || !PopedNode->NearNodes[j].IsValid())continue;
					if (PopedNode->NearNodes[k]->GetF() > PopedNode->NearNodes[j]->GetF())
						PopedNode->NearNodes.Swap(k, j);
				}

			}

```
방문한 이 노드가 Goal이 아니라면 인근 노드들의 유효성을 검사한 후 F Count를 계산했습니다.<br>
검사가 끝난 후, 경로를 표시하기 위해서 List 형태로 Node들을 연결 시키기 때문에 주변 노드들의 이전 노드 값으로 자신을 지정합니다.<br>
그리고 Near Node들의 배열 순서를 Fcount순으로 다시 정렬을 합니다. 경우의 수가 많지 않기 때문에 Bubble Sort를 진행했습니다.<br>
F,G,H 카운트의 계산의 기준은 객체의 좌표 벡터 값으로 했습니다. <br>

```c++
			
			//정렬된 순서대로 넣는다
			for (auto it : PopedNode->NearNodes)
			{
				
				//유효하지 않다면 넘어간다
				if (!it.IsValid())continue;

				//방문했던 노드면 다시 안 넣어도 된다
				if (it->IsVisitedNode())continue;
				//PopedNode->VisitNode();
			//	EGLOG(Warning, TEXT("Enqueue : %s"), *it->GetName());
				ToVisitNodes.Enqueue(it.Get());


			}

		

		}
	}
    //================ While 루프 종료 ==============

	//골 노드를 찾았다면 경로들을 활성화 시켜준다
	if (GoalNode.IsValid())
		ShowPath(EPathTarget::Gate);
}
```

정렬된 순서대로 ToVisitNodes에 넣어줍니다. <br>
While 루프가 끝나고 Goal Node를 발견해서 찾았다면, Node에 지정한 이전 노드들을 활성화 시켜 경로를 표시하는 방법입니다.


## 구현시 집중한 점
트리 형태의 구조인데 Astar가 과연 적용이 될까하는 의문이 있었지만 결과적으로 경로는 잘 표시가 됐습니다.<br>
이 것을 구현할 때 집중한 점은 계산을 시작하는 시점이 Player가 노드에 닿았을 때 시작하기 때문에 이 작업 때문에 성능이 눈에 띄게 떨어지는 경우는 없어야 된다는 생각 뿐이였습니다. 눈에 띄는 프레임 변화 없이 경로가 잘 표시 되서 좋았습니다. 

## 구현시 어려운 점
AStar 알고리즘을 정확히 이해하고 만들기 위해 AStar를 공부하는 과정이 어려웠습니다. F,G,H라는 알파벳을 변수로 사용한 탓에 이게 무슨 의미인지 햇갈렸습니다. 공부를 끝내고 난 뒤 F,G,H에 각각 이름을 새로 붙일지 고민을 했지만,  전 세계 사람들이 F,G,H로 사용하기 때문에 포기했습니다. 이 작업을 통해 게임 속에 길 찾기를 적용 시켜보는 경험을 하게 됐고 알고리즘이 없었더라면 이걸 어떻게 구현 했을지 막막하다는 생각이 들어 이런 알고리즘을 만들어주신 분들께 감사한 마음을 가지게 됐습니다.

## 이 방법의 단점
이 방법을 사용할 경우, 노드들을 에디터에서 이어 붙여주는 작업이 필요하기 때문에 좋은 작업은 아닙니다. 어떻게하면 자동으로 서로 붙일 수 있을지 방법을 찾고 싶어졌습니다.