# ゲームシーンを作成する準備

まずはゲームシーンを作成したいと思いますが、作成する前に素材等を用意する必要がありますので、今回は準備を進めたいと思います。

## プロジェクトに素材を追加

UnityAssetStoreから `Sunny Land` という素材を探してきて追加します。

https://assetstore.unity.com/packages/2d/characters/sunny-land-103349

![](images/201803221728.png)

`Add to My Assets` ボタンを選択して、Unityにログイン後に再度ボタンを押すと、現在開いているプロジェクトへ追加する事ができます。

![](images/201803221744.png)

## 画像用のフォルダを追加

素材の追加が終わったら、画像用のフォルダを作成して、その中に必要なものを入れておきます。  
Projectタブの下のエリアで右クリックしたらメニューが表示され、その中の `Create > Folder` を選択してフォルダを作成してください。フォルダ名は `Sprites` にしておきます。

![](images/201803230923.png)

先ほど追加した `Sprites` フォルダに、`Sunnyland` から `Environment` `Items` `player` フォルダをドラックして移動します。 残りの `Sunnyland` フォルダは不要になりましたので、削除しても大丈夫です。

![](images/201803230927.png)

## テクスチャの設定を変更

インポートしてきたテクスチャを、そのまま使用すると画面に対して小さくなってしまうので、各テクスチャの設定を変更します。

先ほど追加した `player` フォルダ内のテクスチャを全て選択して、`Pixels To Units` を `33` に変更後、 `Apply` ボタンを押して変更してください。

>Texture Type: Sprite (2D と UI)  
>Pixels To Units … ワールド座標における 1 距離単位に相当するスプライト画像イメージの幅/高さのピクセル数です。

https://docs.unity3d.com/ja/540/Manual/class-TextureImporter.html

![](images/201803231043.png)

あと同じように、`Environment` `Items` を変更してください。

フォルダ | Pixels To Units
:-- | :--
player | 33
Environment | 16
Items | 16


## スマートフォン用の設定

ツールバーの `File > Build Settings` を選択して、左のPlatformから `iOS` を選択 (Androidの場合は `Android` を選択)。
その後、 `Switch Platform` ボタンで環境を切り替えます。

![](images/201803221810.png)

切り替えた後、`Game` タブの下にある、画面サイズを `iPhone 5 Tall (9:16)` に変更。

![](images/201803221817.png)

## シーンの作成

ツールバーから `File > Save Scene as` を選択して、 `GameScene` で保存。
保存したら、Projectに `GameScene` が追加されます。

![](images/201803222024.png)

---

lesson4が終わった段階のプロジェクト

https://github.com/kunitoku/ActionGame/tree/533f7bb2406ed9ee299071653a29c5267c56db4d

