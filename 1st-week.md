# 授業の流れの説明
- 2D ゲームを作る
  1. 第１ターム - ブロック崩し
  1. 第２ターム - スクロールシューティングゲーム

# 環境の確認
1. Unity と Visual Studio がインストールされ、正しくセットアップされているか確認する
1. Unity のバージョンと Unity Hub
1. バージョンの確認方法と読み方

（※）この授業では Unity 2018.2 を標準とします

# Standard Asset のパッケージをダウンロードする
負荷分散のためにダウンロードする場所を複数用意したので、いずれかから .unitypackage ファイルをダウンロードしてください

- [OneDrive](https://1drv.ms/u/s!ArNaQ-ltyU31vh5RGfc2ZwPqqzj1)
- [DropBox](https://www.dropbox.com/s/vlipl9ybdvkq7jr/Standard%20Assets.unitypackage?dl=0)
- [Google Drive](https://drive.google.com/open?id=1mgmC3-5ADr0R9SUS8pzHzOr2Q3iXspPp)
- G-Server の Public
- [公式のダウンロードページ](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-32351)

# まずは使ってみる
1. Standard Asset をセットアップする（Unity 2018.2 以前のみ）
1. 新しいプロジェクトを作る
1. Standard Asset をプロジェクトにインポートする
    - Unity 2018.2 以前の場合: Assets メニュー > Import Package > 2D を選び、インポートする
    - Unity 2018.3 以降の場合: .unitypackage ファイルを使って、まとめて全部インポートする
1. Unity の各ウィンドウの説明
1. 用語の説明
    - アセット
    - シーン
    - オブジェクト (GameObject)

## 参考

1. [主なウィンドウ](https://docs.unity3d.com/ja/current/Manual/UsingTheEditor.html)
1. [その他のウィンドウ](https://docs.unity3d.com/ja/current/Manual/OtherViews.html)

# Standard Asset を組み合わせて動かしてみる
1. /Assets/Standard Assets/2D/Prefabs 以下の次のアセットをシーンに適当に配置する
    - CharacterRobotBoy（一つだけ配置する）
    - CratePink（複数配置してよい）
    - Platform??x01（複数配置してよい）
    - PlatformRamp（複数配置してよい）
1. シーンを実行し、動作を確認する
1. 実行を停止する
1. Main Camera オブジェクトに Camera 2D Follow を追加し、Target に CharacterRobotBoy をアサインする
1. シーンを実行し、動作を確認する

（※）アサインとは設定でオブジェクトを割り当てるべきところに割り当てること

# エディターウインドウをレイアウトする

各ウインドウを閉じたり、呼び出したり、レイアウトを変えてみよう。

## 参考

- [ワークスペースのカスタマイズ](https://docs.unity3d.com/ja/2018.1/Manual/CustomizingYourWorkspace.html)

# 学習リソース
- [玉転がし](https://unity3d.com/jp/learn/tutorials/s/roll-ball-tutorial)
- [2D Game Kit チュートリアル](https://unity3d.com/jp/learn/tutorials/s/2d-game-kit)
- Standard Asset の使い方
    - [Standard Assets - Asset Store](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-32351)
    - [Unity5で新しくなった新StandardAssetsと、Sample Assets（Beta)](http://tsubakit1.hateblo.jp/entry/2015/03/10/042846)
    - [Standard Assetsのサンプルゲームまとめ。アイデア探しに使えます！](https://miyagame.net/standard-assets/)
    - [1日目：UnityのStandard Assetsで遊ぶ～車編～](http://www.rcc.ritsumei.ac.jp/?p=6421)
    - [スタンダードアセットのEnvironmentを使用して水面を作成する手順](https://xr-hub.com/archives/3452)
    - [Unityでアセットのインポートをし、キャラクターを動かすまで](https://gametukurikata.com/operation/assetimport)

（※）書籍/チュートリアル/自分の作りたいものを作る の違いについて