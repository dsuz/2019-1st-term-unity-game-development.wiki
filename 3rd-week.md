# 今回のテーマ
1. 当たり判定
    - コライダーとトリガーの違いを知る
1. スクリプト コンポーネントを使う

以上を学ぶことで次のように「崩せるブロック」を作る。

![image](https://user-images.githubusercontent.com/4126881/57576925-d3e67600-74a6-11e9-985d-f1402c912de5.gif)

# 崩せるブロック (TargetBlock) を作る
1. [TargetBlockAssets.unitypackage](https://github.com/dsuz/2019-1st-term-unity-game-development/raw/master/UnityPackages/TargetBlockAssets.unitypackage) をダウンロードしてインポートする
    - この unitypackage には崩せるブロックを作るためのアセット（画像・スクリプト）が含まれている
1. /Assets/Sprites/Blocks/ 以下にある画像を画面上に配置する
   - 名前を変更しておく（例: BlockDarkGrey）
1. BlockDarkGrey に Box Collider 2D コンポーネントを追加する
2. シーンを実行し、ボールが当たると跳ね返ることを確認する
3. BlockDarkGrey に TargetBlockController コンポーネントを追加する
1. ボールに BallTag というタグを設定する
    1. メニューから Edit > Project Settings > Tags and Layers を選ぶ
    1. Tags に新しいタグ "BallTag" を追加する（Case Sensitive であることに注意すること）
        - ![image](https://user-images.githubusercontent.com/4126881/57698278-3babe500-7690-11e9-82bf-e2a03c5e4c38.png)
    1. シーン上のボールオブジェクトを選び、Inspector から Tag に "BallTag" を設定する
        - ![image](https://user-images.githubusercontent.com/4126881/57698282-3d75a880-7690-11e9-9d09-0980438e3fe1.png)
4. シーンを実行し、ボールが当たると跳ね返り、かつブロックが消えることを確認する
5. ブロック画像は３色用意しているので、少なくとも各色の「崩せるブロック」を一つ以上ずつ作り、画面上に配置して遊んでみる
6. Scene ウィンドウ上で v キーを押しながらオブジェクトを移動させると、他のオブジェクトにスナップさせることができる
    - 参考: [Unity初心者が知っておくと少しだけ幸せになれる、シーンにオブジェクトを配置する時に使える18のTips+10](http://tsubakit1.hateblo.jp/entry/2015/04/21/031048)

## 当たり判定について理解する
1. [TargetBlockController](https://github.com/dsuz/2019-1st-term-unity-game-development/blob/master/Assets/Scripts/TargetBlockController.cs) の内容を確認する
2. Collider のコライダーモード（デフォルト）とトリガーモードの違いを確認する
    - TargetBlock のオブジェクトに追加されている「Box Collider 2D コンポーネント」の Is Trigger にチェックを入れて、どのように動きが変わるか確認する

参考

- [OnCollisionEnter2D](https://docs.unity3d.com/ja/current/ScriptReference/Collider2D.OnCollisionEnter2D.html)
- [OnTriggerEnter2D](https://docs.unity3d.com/ja/current/ScriptReference/MonoBehaviour.OnTriggerEnter2D.html)

# プレハブを作る
1. プレハブとは何か
1. プレハブを作る
    1. Project ウィンドウに Prefabs というフォルダを作る
    2. Hierachy 上のオブジェクトを Project ウィンドウにドラッグ＆ドロップする
    3. Project ウィンドウにオブジェクトができる。これがプレハブである。
    4. プレハブを Project ウィンドウから Scene/Hierarchy ウィンドウにドラッグ＆ドロップすると、既に設定されたオブジェクトを設置することができる
    5. /Assets/Prefabs/ に以下の３つのプレハブを作る
       - BlockDarkGreyPrefab
       - BlockLightGrayPrefab
       - BlockOrangePrefab

参考

- [プレハブ](https://docs.unity3d.com/ja/2018.2/Manual/Prefabs.html)
- [複製が簡単にできる！Unityでプレハブ（Prefabs）を作る方法【初心者向け】](https://techacademy.jp/magazine/2553)
- [オブジェクトを動的生成!prefabを使いこなそう!](https://www.sejuku.net/blog/54672)

# ブロックを自動生成する
1. シーン内に新しく GameObject を作り、名前を TargetBlockGenerator に変更する
2. オブジェクトに TargetBlockGenerator コンポーネントを追加する
3. 以下のように TargetBlockGenerator コンポーネントを設定する
    - ![image](https://user-images.githubusercontent.com/4126881/57584167-51e06680-7513-11e9-904b-f1736b3476f7.png)
1. シーンを実行して、ブロックが整列して生成されることを確認する

## 説明
1. TargetBlockGenerator スクリプトの内容について
2. 「目に見える機能」がないオブジェクトもあることを知っておくこと

# まとめ
- 当たり判定にはコライダーモードとトリガーモードがある
- 接触したら何かを実行するためには OnCollisionEnter2D, OnTriggerEnter2D を使う
- Tag を使ってオブジェクトを分類できる
- Visual Studio のオートコンプリートを積極的に使っていく
- プレハブを使えば同じ構成のオブジェクトを簡単に複製できる
- 目には見えないが裏で処理をするオブジェクトもある

# その他
今週に行った Q&A は、[[３週目の質問と回答]] にまとめました。