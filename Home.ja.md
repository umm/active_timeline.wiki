[ [English](Home.md) | **Japanese** ]

# ActiveTimeline とは

![Screenshot](https://user-images.githubusercontent.com/838945/47638855-244d5480-dba3-11e8-9122-919f22b53fb8.png)

Timeline にロジカルな処理を追加するためのライブラリです。

本来は、時間軸を一方通行にすすむだけの機能である Timeline に対して、コーディングを要すること無くロジカルな条件に基づいた時間ジャンプなどの機能を組み入れることができるようになります。

# Predicate と Behaviour と Condition

ActiveTimeline には、Predicate, Behaviour, Condition という3つの重要な概念があります。

これらを適切に組み合わせて Timeline を作成することで、コーディング不要のロジック構築ができるようになります。

## Predicate

後述の Behaviour の詳細を決定するための**述語**です。

「どの条件を満たしたときに？」や「（遷移を伴う Behaviour の場合は）行き先は？」などといった情報などを管理します。

### パラメータ

* **Condition**
    * Behaviour を発動するための条件
    * Condition Component （後述）を指定する
* **Check Every Frame**
    * Condition を毎フレームチェックするかどうか
    * チェックが付いていない場合は、Behaviour Clip の最終フレームで判定を行う
* **Type**
    * 遷移を伴う Behaviour の場合に設定
    * 以下の6種類を用意
        * Time
        * Frame
        * First
        * Last
        * Clip
        * PlayableDirector
* **(Value)**
    * Type に応じたパラメータ
    * Time, Frame, Clip, PlayableDirector の場合にそれぞれ対応する値を設定する

## Behaviour

Timeline の Track 上に配置する Clip として表現される**「できること」の実体**です。

「別のクリップにジャンプする」や「クリップの時間内をループする」など、これまで一方通行だった時間軸を自由に操作できるようになります。

現在用意されている Behaviour は以下の通りです。

* JumpBehaviour
* LoopBehaviour
* WaitBehaviour
* SwitchBehaviour
* LabelBehaviour

### JumpBehaviour

Predicate が示す位置にジャンプします。

Predicate の Condition を満たさなかった場合は、ジャンプせずに素通りします。

### LoopBehaviour

Predicate を満たすまでクリップ内をループし続けます。

無限ループを防ぐために、Condition が与えられていない場合は、素通りします。

### WaitBehaviour

Predicate を満たすまで Timeline の時を止めます。

無限停止を防ぐために、Condition が与えられていない場合は、素通りします。

### SwitchBehaviour

複数の Predicate の中で最初に満たされたものが持つ位置にジャンプします。

Predicate が1つも設定されていない場合や、何れの Predicate も満たさなかった場合は素通りします。

複数の Predicate が同一フレームで満たされた場合は、リストの上にあるものを優先します。

なお、Condition などで用いている ExposedReference の仕様上、コピーした行同士で同じインスタンスになってしまう可能性があるので、その場合は `Unexpose Property` をしてから再設定する必要があります。

![Unexpose Property](https://user-images.githubusercontent.com/838945/47638371-b6545d80-dba1-11e8-9b96-3aa79c14b774.png)

### LabelBehaviour

Predicate の Type に Clip を指定する場合のジャンプ先として指定するためのラベルです。

この Behaviour 自体は何の機能も持ちません。

## Condition

Predicate に設定する**条件**です。

少しだけ複雑な論理演算や入力イベントなど、多彩な条件を用意しています。

一部の Condition は、別の Condition を指定できるようになっており、組み合わせることで「ボタンが3回クリックされたら発火」といったロジックを組むことができます。

現在用意されている Condition は以下の通りです。

* 論理演算系
    * And
    * Or
* プリミティブ値系
    * Bool
    * Int
    * Float
    * String
* 入力イベント系
    * PointerClick
    * PointerDown
    * PointerUp
    * PointerEnter
    * PointerExit
    * BeginDrag
    * EndDrag
    * Drag
    * Drop
* その他
    * Timer
    * Counter

### And, Or

2つの Condition が満たされたときに発火させる。

And は両方が満たされたとき、Or は何れかが満たされたとき。

### Bool, Int, Float, String

Actual の値が Expected と一致した際に発火させる。

基本的にはスクリプトから値を変更する。

### 入力イベント系

Condition が設定されている GameObject にアタッチされている何らかの UIBehaviour に該当するイベントが発生した際に発火させる。

### Timer

Clip 開始時点から閾秒数が経過すると発火する。

Clip 開始時点でリセットするかどうかを選択可能。

### Counter

Condition に設定した条件が閾回数発火されると発火する。

Clip 開始時点でリセットするかどうかを選択可能。
