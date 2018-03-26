# 2D 物理演算

今回はプレイヤーに物理演算処理を追加して、アクションゲームの落下処理や地面に着地する処理を追加していきます。主に使うものとして `Rigidbody 2D` と `Collider2D` を使っていきますので、下のマニュアルも参考にしてみてください。

https://docs.unity3d.com/ja/current/Manual/class-Rigidbody2D.html

https://docs.unity3d.com/ja/current/Manual/Collider2D.html

## プレイヤーの配置

プレイヤーの画像 `Sprites > player > idle > player-idle-1` をドラックして `Scene` に貼り付けてください。

![](images/201803231149.png)

貼り付けたら、 `Hierarchy` に `player-idle-1` が追加されるので、こちらのオブジェクト名を `Player` に変更。

`Inspector` の `Transform` の `Position` を全て `0` に変更。

![](images/201803231211.png)

## 重力にしたがって落下するようにする

`Player` を選択した状態で `Inspector` の `Add Component` をクリックして、 `Rigidbody 2D` を検索して追加。
追加できたら、試しに実行して、どのような感じになるか確認してみてください。下に落下するようになっていたら大丈夫です。

![](images/201803231332.png)


## プレイヤーに当たり判定を追加

次にプレイヤーに当たり判定を追加します。
先ほどと同じように `Player` を選択した状態で `Inspector` の `Add Component` をクリックして、 `Circle Collider 2D` と `Box Collider 2D` を検索して追加。その後、 `Edit Collider` を選択して当たり判定の範囲を調整してください。

![](images/201803231354.png)

範囲を下のように調整。

![](images/201803231707.png)

## 地面を作成

地面となる画像と当たり判定を用意して、実行時にどのような動作になるのか確認するために、仮で `Sprites > Environment > props > big-crate` を配置してみます。

![](images/201803231822.png)

地面となる画像を配置できたら、`Inspector` の `Add Component` から `Box Collider 2D` を検索して追加して、実行してみてください。実行したら、地面に着地できるようになっています。

![](images/201803260937.png)

## プレイヤーの回転を防止

先ほど実行した時にプレイヤーが横に倒れてしまったと思いますが、これはプレイヤーの足元に円形のコライダーを追加したので、そのようになっています。横に倒れて欲しくないので、 `Freeze Rotation` で回転を防止してみます。  

`Player` を選択して `Inspector > Rigidbody 2D > Constraints > Freeze Rotation` の `Z` にチェックを入れます。この状態で実行したら、今度は横に倒れなくなります。

![](images/201803260950.png)

---

lesson5が終わった段階のプロジェクト

https://github.com/kunitoku/ActionGame/tree/e6016470b7b1cb35c6523ae2f6f459d563cff49a