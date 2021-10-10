# About AI
Index<br>

- [1.Grunt](#1.Grunt)
- [2.Gunner](#2.Gunner)
- [3.Boss](#3.Boss)

--- 

## 1.Grunt
Gurnt Type의 Ai의 컨셉은 거리 중심 판단입니다.<br>
거리에 따라 가까운 경우 근접 공격을 충분히 멀 경우 원거리 공격을 합니다.<br>

### Tree
<img src="https://user-images.githubusercontent.com/37619106/136706618-a3529d29-1385-486e-8026-cb76d7d75e0a.PNG"><br>
 - 이미지를 새 창으로 열어보시면 편합니다.

플레이어를 탐지 했을 경우, 위치에 따라 거리를 측정합니다. 
거리의 입력 값에 따라 조절할 수 있게 Conditioner를 만들었습니다.



## 2.Gunner

이 캐릭터는 원래 Grunt 보다 복잡한 움직임을 표현하고 하였습니다.<br>
하지만 이 캐릭터가 도망가면서 총을 쏘거나 엄폐를 하거나 주변의 동료들을 부를 경우, 게임의 난이도가 너무 어려워져서 포기하게 됐습니다. 총을 쏘면서 플레이어에게 사격을 가하는 형태로 난이도를 조정했습니다. 

### Tree

<img src="https://user-images.githubusercontent.com/37619106/136706622-939f2a74-a8d9-4895-a622-718a15a68bbd.PNG"><br>



## 3.Boss

이 캐릭터의 행동을 만들기 위해서 'God of War'를 플레이 하면서 분석 했습니다.<br>
그 중 발키리의 패턴을 집중해서 봤습니다. 패턴에 따라 플레이어에게 요구되는 행동을 할 경우 피할 수 있지만 그렇지 않을 경우 큰 피해를 입히는 성격을 띄고 있었습니다. 집중해서 플레이하고 분석을 위해 리플레이를 봤습니다. 생각보다 패턴은 적었습니다. 이 점을 착안해서 저는 Boss의 패턴을 회피하는 것을 요구하는 컨셉으로 패턴을 만들었습니다. <br>


### Tree

- Overview

<img src="https://user-images.githubusercontent.com/37619106/136706623-ed807bb3-709d-4c91-9e27-36a7c6f2868b.PNG"><br>

Boss는 판단의 주체를 에셋의 컨셉에 맞게 MP 기반으로 하였습니다. 행동의 결정은 4가지 패턴 중 랜덤하게 실행 되지만, 각 패턴 별로 요구하는 MP의 양이 존재합니다. 공격을 할 때마다 MP는 소비되고 MP가 공격의 요구량 보다 낮아지면 충전하는 시간을 가지게 됩니다. 저는 이 때를 공격하는 기회로 기획했습니다.<br>
플레이어에게 Boss가 공격할 때는 회피나 막는 것을 권장하고 MP가 다 떨어지면 그 때 공격하도록 구성했습니다.

- Start

<img src="https://user-images.githubusercontent.com/37619106/136706625-106772b7-d299-423e-9e4f-02c5d5b3535b.PNG"><br>
BT가 시작되면 MP의 양부터 체크를 했습니다. MP가 50보다 적다면 MP를 충전하는 패턴을 실행합니다.<br>
중앙의 Selector는 공격 패턴이 성공하면 True를 반환합니다.<br>
패턴을 실행하지 못 하면 다시 패턴을 정하게 됩니다.<br>

- Pattern 1
<img src="https://user-images.githubusercontent.com/37619106/136708105-72977c3b-dcc7-402e-a398-dc69ee54520a.PNG"><br>

- Pattern 2
<img src="https://user-images.githubusercontent.com/37619106/136708107-b261343e-d323-4fa4-9592-4bca3e772322.PNG"><br>

- Pattern 3
<img src="https://user-images.githubusercontent.com/37619106/136708108-4ec6846a-5e05-4d43-83f3-082380865f70.PNG"><br>

- Pattern 4
<img src="https://user-images.githubusercontent.com/37619106/136708109-6d9d9633-f9cc-4423-bd45-8fca0797e997.PNG"><br>

## 구현시 어려웠던 점


---

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)