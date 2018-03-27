# ステージを作成

## 仮で置いていた地面を削除

lesson05で物理演算の動作を見るために仮で置いていた、地面（big-crate）を削除。 `big-crate` を選択した状態で `右クリック > Delete` で削除。

![](images/201803271357.png)

## パレット用のフォルダを用意

プロジェクトウインドウを右クリックして `Palettes` フォルダを追加。

## Tile Palette の作成

メニューバーから `Window > Tile Palette` を選択。

![](images/201803271405.png)

タイルパレットウインドウの `Create New Palette` を選択。

![](images/201803271409.png)

パレット名を `MapMapPalette` にして、先ほど追加したフォルダ `Palettes` に保存。

![](images/201803271421.png)

## タイル用のフォルダを用意

プロジェクトウインドウを右クリックして `Tiles` フォルダを追加。

## タイル画像をパレットに追加

`Sprites > Environment > tileset-sliced` 

![](images/201803271428.png)


## パレットにタイルが追加されたことを確認

`Tiles` フォルダに先ほど追加したタイルが入っていることを確認。

![](images/201803271432.png)

## Tilemapを追加

ヒエラルキーウインドウで右クリックして `2D Object > Tilemap` を選択。

![](images/201803271436.png)


## 描画優先を変更

プレイヤーの後ろ側にタイルを置きたいので、 `Order in Layer` を `-1` にします。

![](images/201803271500.png)

## 当たり判定を追加

`Add Component` から `Titlemap Collider 2D` を検索して追加する。

![](images/201803271505.png)

## タイルを配置

`Tile Palette` から貼りたいタイルを選び、`Scene` ビュー側に配置していく。

![](images/201803271512.png)

## 実行

実行してみて、地面に着地できるようになっているか確認。

## プレイヤーの動きに合わせてカメラを移動

プロジェクトウインドウで右クリックをして、`Create > C# Script` を選択してスクリプトを追加。 ファイル名は `CameraController` とします。

スクリプトが増えてきたので、`Scripts` フォルダを追加して、そちらにまとめて置きます。

ファイルを開き、下記のコードを記述。

```cs
using UnityEngine;

public class CameraController : MonoBehaviour
{
    private GameObject _player;

    private void Start()
    {
        _player = GameObject.Find("Player");
    }

    private void Update()
    {
        var playerPos = _player.transform.position;
        transform.position = new Vector3(transform.position.x, playerPos.y, transform.position.z);
    }
}
```

スクリプトを用意できたら、それを `Main Camera` にアタッチします。

![](images/201803271541.png)

実行してプレイヤーを操作したら、カメラが付いて来るようになっていると思います。

## ゴールを設置

ステージを下のような感じにして、一番上にゴールとなる、`Gem` を配置します。
`Sprites > Items > gem > gem-1` をヒエラルキーウインドウにドラック＆ドロップ。その後、ファイル名を `Gem` にして座標を修正して一番上に置いておきます。

![](images/201803271559.png)

## ゴールの当たり判定を追加

ヒエラルキーウインドウの `Gem` を選択した状態で、インスペクターウインドウの `Add Component` から `Box Collider 2D` を探してきて追加。

今回はゴールに触れたら判定するようにするので `Is Trigger` にチェックを入れます。

![](images/201803271608.png)

## ゴールに当たった時の処理を追加

`PlayerController` を開き、下記のメソッドを `PlayerController` クラスの中に追加。

```cs
private void OnTriggerEnter2D(Collider2D other)
{
    Debug.Log("ゴール");
}
```

## 画面外に出た時の処理を追加

`PlayerController` を開き、下記をコードを `Update` メソッドの最後に追加。

```cs
// 画面外に出た時の処理
if (!(transform.position.y < -5)) return;
transform.position = Vector3.zero;
_rigid2D.velocity = Vector2.zero;
```

## 背景を追加してステージを完成させる

下のように背景画像を入れてステージを完成させます。
画像を配置するときに、 `Order in Layer` の値を調整してプレイヤーより優先度を低くして被らないようにしてください。

![](images/201803271627.png)

---

lesson8が終わった段階のプロジェクト

https://github.com/kunitoku/ActionGame/tree/19ca9e4946f84984ec17e19de76090e086c216be
