# シーン

## シーン用のフォルダを追加

プロジェクトウインドウで、`右クリック > Create > Folder` でフォルダを追加。フォルダ名は `Scenes` にして、 `GameScene` をフォルダに移動。

## クリアシーンを作成

メニューバーから `File > New Scene` を選択。次に同じメニューバーから `File > Save Scene as...` を選択して、保存先を先ほど追加した `Scenes` フォルダにして、ファイル名を `ClearScene` として保存します。

![](images/201803281112.png)

## クリアシーンの背景画像を追加

クリアシーンに背景画像を追加します。 `Sprites > Environment > back` をドラック＆ドロップで貼り付ける。

![](images/201803281122.png)

## テキストを追加

ヒエラルキーウインドウで `右クリック > UI > Text` を選択。

![](images/201803281131.png)

## テキストの内容を変更

ヒエラルキーウインドウで先ほど追加した `Text` を選択した状態で、インスペクターウインドウの値を変更します。

変更箇所 | 値
:-- | :--
Pos X | 0
Pos Y | 0
Pos Z | 0
Width | 200
Height | 50
Text | Game Clear
Font Style | Bold
Font Size | 25
Alignment | 中央

![](images/201803281137.png)

## スクリプトを追加

プロジェクトウインドウの `Scripts` フォルダを選択した状態で、 `右クリック > Create > C# Script` ファイルを追加。 ファイル名を `ClearDirector` にして、下記のコードを記述。

```cs
using UnityEngine;
using UnityEngine.SceneManagement;

public class ClearDirector : MonoBehaviour
{
    private void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            SceneManager.LoadScene("GameScene");
        }
    }
}
```

## 空のゲームオブジェクトを追加して、スクリプトをアタッチ

ヒエラルキーウインドウで `右クリック > Create Empty` を選択して空のゲームオブジェクトを作成して名前を `ClearDirector` にする。作成したゲームオブジェクトに `ClearDirector` スクリプトをドラック＆ドロップでアタッチする。

![](images/201803281200.png)

## シーンを登録

メニューバーから `File > Builed Settings` を選び、 `Builed Settings` ウインドウを開きます。そこに `GameScene` `ClearScene` を貼り付けて、`GameScene` が最初に来るよう移動しておきます。

![](images/201803281209.png)

## 動作確認

`ClearScene` を開いた状態で実行してみてください。画面をクリックしたら `GameScene` に遷移するようになっていると思います。

## ゲームシーンからクリアシーンへ

`PlayerController` を下記のように修正。この処理を追加することによってゴールした時に、クリア画面に遷移するようになったと思います。

```cs
using UnityEngine.SceneManagement;

void OnTriggerEnter2D(Collider2D other) {
    Debug.Log("ゴール");
    SceneManager.LoadScene("ClearScene");
}
```

---

lesson9が終わった段階のプロジェクト

https://github.com/kunitoku/ActionGame/tree/2dd80e13190b6d37a7bd9ba5efdc974f81186dc4