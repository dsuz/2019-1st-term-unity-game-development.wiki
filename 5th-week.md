# プロジェクトが失われてしまった人は

新しく空の Unity プロジェクト (2D) を作り、[4thWeekCompleted.unitypackage](https://github.com/dsuz/2019-1st-term-unity-game-development/raw/master/UnityPackages/4thWeekCompleted.unitypackage) をインポートすることで先週の授業終了時の状態になる。

# 今回のテーマ

- 音 (audio) を鳴らす
- Sprite を入れ替える
- Asset Store の使い方
- Animation の基礎

# 今回使うアセットをダウンロードする

1. [5thWeekAssets.unitypackage](https://github.com/dsuz/2019-1st-term-unity-game-development/raw/master/UnityPackages/5thWeekAssets.unitypackage) をダウンロードしてインポートする
   - 今回インポートするアセットは以下の通り
     - ![image](https://user-images.githubusercontent.com/4126881/58381864-e233a680-7ffd-11e9-9ec2-ad1f6cbf62ab.png)

# BGM を鳴らす

1. シーンに空のオブジェクトを追加し、名前を BGM に変える
2. BGM オブジェクトに AudioSource コンポーネントを追加し、以下の設定をする
   - AudioClip に Music Dreamy010 を追加する
   - "Play On Awake" にチェックが入っていることを確認する
   - Loop にチェックを入れる
3. シーンを再生し、設定した BGM が鳴ることを確認する

## 説明

1. AudioSource コンポーネントの意味と設定項目を確認していく
   - AudioClip - 鳴らす音声ファイル（アセット）
   - Play On Awake - オブジェクトが生成されたら自動的に再生する
   - Loop - チェックを入れるとループする
2. AudioClip のアセットを Project ウィンドウで選択して、設定項目を確認し、プレビュー/再生を確認する
3. カメラのオブジェクトに AudioLister が付いていることを確認する

# 効果音を鳴らす

1. Ball オブジェクトに AudioSource コンポーネントを追加する
2. Ball オブジェクトの BallController コンポーネント - Sfx に /Assets/Sounds/coin_26 をアサインする
3. シーンを実行し、Ball が何かにぶつかるたびに効果音が鳴ることを確認する

## 説明

1. 効果音を鳴らす処理は BallController に実装されている
2. AudioSource.PlayOneShot(AudioClip clip) で、指定した clip を鳴らすことができる
   - AudioSource.Play() では、AudioSource.clip で代入（アサイン）した AudioClip を鳴らすことができる

## 課題 1.

現状では、Killzone に接触してミスとなった時も効果音が鳴ってしまう。この問題を解決し、Killzone に接触した場合には効果音がならないように修正せよ。

以下のポイントを考えた後に、実際に修正の作業を行うとよい。

1. Killzone に接触した時に効果音が鳴るのはなぜか
2. Killzone に接触した時には効果音を鳴らさないようにするにはどうすればよいか

## 課題 2.

以下の効果音を鳴らすように修正を加えよ。

1. ゲームオーバー時に /Assets/Sounds/game_over_04 の効果音を鳴らす
2. ゲームクリアー時（ブロックを全て破壊した時）に /Assets/Sounds/DM-CGS-12 の効果音を鳴らす

## 参考

- [オーディオソース（マニュアル）](https://docs.unity3d.com/ja/current/Manual/class-AudioSource.html)
- [AudioSource（スクリプト リファレンス）](https://docs.unity3d.com/ja/current/ScriptReference/AudioSource.html)


# Asset Store でアセットを探す

1. Asset Store でアセットを探す時、Unity Editor 上で探す場合は Asset Store のウィンドウを Maximize するとよい
   - もしくはブラウザで [assetstore.unity3d.com](https://www.assetstore.unity3d.com/) を開くとよい
2. カテゴリや価格等でアセットをフィルタリングすることができる

# スプライトを差し替える

1. Project ウィンドウから /Assets/Sprites/Block/BricksWide アセットを選択し、Inspector から Sprite Editor を起動する
   - ![image](https://user-images.githubusercontent.com/4126881/58382747-f9c45c80-8008-11e9-9e8b-9b69aead454b.png)
2. 各設定の意味を確認していく
   - スプライトシートとは何か

## 参考

- [スプライトエディター(マニュアル)](https://docs.unity3d.com/ja/current/Manual/SpriteEditor.html)
- [スプライトエディター（日本語字幕付き動画）](https://unity3d.com/jp/learn/tutorials/topics/2d-game-creation/sprite-editor)

## 課題 3.

- /Assets/Sprites/Blocks/BricksWide 内のスプライト BricksWide_0~5 を使って TargetBlock のプレハブを 6 つ作り、TargetBlockGenerator にそれら 6 つのプレハブを設定してステージを自動生成せよ
  - ![image](https://user-images.githubusercontent.com/4126881/58382948-bd463000-800b-11e9-99d3-0d8590ce4ce1.png)
- このようなステージを作成せよ
  - ![image](https://user-images.githubusercontent.com/4126881/58382963-ea92de00-800b-11e9-885b-33df03540a78.png)

# キャラクターをアニメーションさせる

## Animation と Animator Controller を作る

1. /Assets/Sprites/Bird/player_fly_f01~03 をまとめて選択し、Scene または Hierarchy ウィンドウにドラッグ＆ドロップする
   - ![image](https://user-images.githubusercontent.com/4126881/58388807-25bdfd00-805e-11e9-9b20-18b6ac7c9b93.png)
2. "Create New Animation" ウィンドウが New Animation を保存しようとするので、BirdFlapAnimation と名前を付けてアニメーションアセットを保存する（名前は後からでも変えられる）
3. このアイコン ![image](https://user-images.githubusercontent.com/4126881/58388889-869a0500-805f-11e9-9392-3e043f5f5890.png) のアセットが勝手にできているので、名前を BirdAnimationController と名前を変える
   - ![image](https://user-images.githubusercontent.com/4126881/58388913-dd9fda00-805f-11e9-8d39-ebcffe5307ca.png)
4. シーンを実行して、鳥が羽ばたいていることを確認する
5. Hirarchy から鳥のオブジェクトの名前を Bird に変える

### 説明

1. Animation とは何か
2. Animator Controller とは何か
3. Animation と Animator Controller の関係を知る

## Animation の速さを調整する

自動的につくられた Animation では鳥の羽ばたく速さが速すぎるので、以下のようにして Animation の速さを調節する。

1. Project ウィンドウで BirdAnimationController を選び、Window メニューから Animator ウィンドウを開く

   - BirdAnimation を選び、Inspector から Speed を 0.5 に設定する

   - ![image](https://user-images.githubusercontent.com/4126881/58413336-7a3f9780-80b3-11e9-99ae-cc7b05c0e7b2.png)

2. シーンを実行し、鳥の羽ばたく速さが遅くなっていることを確認する

### 説明

1. Animator Controller の State について

## 課題 4. Ball の機能を Bird に移動（移植）する

下の動画のように、今まで Ball が持っていた機能を Bird に移植せよ。

![image](https://user-images.githubusercontent.com/4126881/58431791-6400fe00-80ea-11e9-9c83-091349a95f7b.gif)

### ヒント

以下のように作業するとよいでしょう。

1. Ball オブジェクトを無効（非アクティブ）にする
2. Bird オブジェクトに BallController を追加する
3. Bird オブジェクトに Collider(2D) を追加する
4. Bird に対して各種コンポーネントの設定を Ball と比較しながら、Ball の設定を移していく
   - BallController に対する UI コンポーネント・Audio Clip の設定を適切に行うこと
   - タグも忘れずに設定すること
   - Rigidbody2d の Gravity Scale/Physics Material の設定も忘れずに変更すること
5. StartButton の Button コンポーネント - On Click() に設定されている処理も忘れずに変更すること

## 参考

- [Animation ウインドウの利用法](https://docs.unity3d.com/ja/current/Manual/animeditor-UsingAnimationEditor.html)
- [アニメーターコントローラー アセット](https://docs.unity3d.com/ja/current/Manual/Animator.html)

# まとめ

1. 音を出すためには AudioSource コンポーネントを使う
2. スプライトはスプライトシートで提供されることがある
3. Animation/Animator Controller を使ってアニメーションを制御する
4. スプライトを入れ替えることで見た目を変えられる
5. Asset Store の機能を使って効率的にアセットを探そう