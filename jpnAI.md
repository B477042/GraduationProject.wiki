# About AI
Index<br>

- [1.Grunt](#1.Grunt)
- [2.Gunner](#2.Gunner)
- [3.Boss](#3.Boss)

--- 

## 1.Grunt
Gurnt TypeのAiのコンセプトは距離の中心判断です。<br>
距離に応じて近い場合、近接攻撃を十分に遠いと遠距離攻撃をします。<br>

### Tree
<img src="https://user-images.githubusercontent.com/37619106/136706618-a3529d29-1385-486e-8026-cb76d7d75e0a.PNG"><br>
 - イメージを新しい窓で開けてみたら楽です。

Playerを検知した場合、位置によって距離を測定します。 
距離の入力値に応じて調節できるようにConditionerを作りました。



## 2.Gunner

このキャラクターは元々のGruntより複雑な動きを表現しようとしました。<br>
しかし、このキャラクターが逃げながら銃を撃ったり掩蔽したり、周りの仲間を呼んだ場合、ゲームの難易度が非常に厳しくなり過ぎてしまいました。 銃を撃ちながらプレイヤーに射撃を加える形で難易度を調整しました。 

### Tree

<img src="https://user-images.githubusercontent.com/37619106/136706622-939f2a74-a8d9-4895-a622-718a15a68bbd.PNG"><br>



## 3.Boss

このキャラクターの行動を作るために「God of War」をプレイしながら分析しました。<br>
その中でヴァルキリーのパターンを集中して見ました。 パターンによってプレイヤーに要求される行動をすると避けられますが、そうでない場合は大きなダメージを与える性格となっていました。 集中してプレーして分析のためにリプレイを見ました。 思ったよりパターンは少なかったです。 この点に着目して、私はBossのパターンを回避することを求めるコンセプトにパターンを作りました。 <br>


### Tree

- Overview

<img src="https://user-images.githubusercontent.com/37619106/136706623-ed807bb3-709d-4c91-9e27-36a7c6f2868b.PNG"><br>

Bossは判断の主体をアセットのコンセプトに合わせてMP基盤としました。 行動の決定は、4つのパターンの中からランダムに実行されますが、各パターンごとに要求されるMPの量が存在します。 攻撃をするたびにMPは消費され、MPが攻撃の要求量より低くなると充電する時間を持ちます。 私はこの時を攻撃する機会に企画しました。<br>
プレイヤーにBossが攻撃する際には回避や阻止を推奨し、MPがすべて無くなったらその時に攻撃するように構成されています。

- Start

<img src="https://user-images.githubusercontent.com/37619106/136706625-106772b7-d299-423e-9e4f-02c5d5b3535b.PNG"><br>
BTが始まればMPの量からチェックしました。 MPが50より少なかったら、MPを充電するパターンを実行します。<br>
中央のSelectorは、攻撃パターンが成功するとTrueを返します。<br>
パターンを実行できないと再びパターンを決めることになります。<br>

- Pattern 1 : 追いかけながらファイヤーボール
<img src="https://user-images.githubusercontent.com/37619106/136708105-72977c3b-dcc7-402e-a398-dc69ee54520a.PNG"><br>
- プレーヤーを直接追撃します。<br>
Teleportを中心とするキャラクターですが、簡単なパターンが出る可能性があるようにしました。
- ボスステージのレベルデザインを変更したため、うまく作動していないので除外することになりました。

- Pattern 2 : Teleport + Thunder
<img src="https://user-images.githubusercontent.com/37619106/136708107-b261343e-d323-4fa4-9592-4bca3e772322.PNG"><br>
 - プレイヤーの周辺をTeleportして攻撃するパターンです。<br>
Teleportをする時、Player周辺の範囲の任意の座標に移動します。<br>
移動する前に、その座標から垂直にRayで底があることを検査します。<br>
もし底がなかったらもう一度座標を決めることになります。
 - 50%の確率で垂直または水平にThunderを使用します。

- Pattern 3 : Teleport + Fireball
<img src="https://user-images.githubusercontent.com/37619106/136708108-4ec6846a-5e05-4d43-83f3-082380865f70.PNG"><br>
- プレイヤーの周辺をTeleportして攻撃するパターンです。<br>
Teleportをする時、Player周辺の範囲の任意の座標に移動します。<br>
移動する前に、その座標から垂直にRayで底があることを検査します。<br>
もし底がなかったらもう一度座標を決めることになります。


- Pattern 4 : 距離ベースの混合パターン + Teleport
<img src="https://user-images.githubusercontent.com/37619106/136708109-6d9d9633-f9cc-4423-bd45-8fca0797e997.PNG"><br>
- 変則的なパターンでテレポートした位置からPlayerまでの距離によって異なる攻撃をするパターンです。<br>
近ければFireballを距離が遠ければThunderを使います。

## 作成する際に難しかった点
 - ゲームのAiを企画したり、作る作業が簡単ではないことに気づきました。<br>
 どうすれば難易度を調節できるのか、 考えないといけませんでした。 どのような値を中心に動くのかを決める過程が、開始前に考えていた難易度よりも高かったです。 この過程を解決するのに学校の講義がとても役に立ちました。 人工知能の理論を学び制作を始めたら、講義を理解するのに役に立ちました。 理論に基づき、ゲームを実現しなければならないという基本をもう一度確認する機会となりました。

---

[Back to Planning & Implementation](https://github.com/B477042/GraduationProject/wiki/Planning-&-Implementation)