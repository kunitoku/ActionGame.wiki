# アニメーション

## プロジェクトウインドウにアニメーション用のフォルダを追加

プロジェクトウインドウ内で右クリックして、新しいフォルダ `Animations` を追加。

![](images/201803261708.png)


## Animationウインドウを開く

ヒエラルキーウインドウの `Player` を選択した状態で、メニューから `Window > Animation` を選択して、アニメーションウインドウを開いてください。

![](images/201803261638.png)


## Animation Clip を作成

ヒエラルキーウインドウの `Player` を選択した状態で、アニメーションウインドウ内の `Create` をクリックして、Animation Clipを作成。保存先は先ほど用意した `Animations` フォルダにして、ファイル名は `Walk.anim` とします。

![](images/201803261742.png)

アニメーションウインドウの `Add Property > Sprite Renderer > Sprite` 
を選択して、 `Sprites > player > run` フォルダ内の画像を順に設置。

![](images/201803261807.png)

![](images/201803261827.png)

もともと設定してあった画像を消して、 0:05 毎に `run` フォルダの画像を貼り付けてください。貼り付けたら下のような感じになります。画像の削除は、削除したい画像を選択した後に、Deleteキーで削除できます。

![](images/201803261902.png)

この状態で実行したら、プレイヤーが歩いているようなアニメーションになると思います。

## 移動時にアニメーションさせる

今は常にアニメーションしていますが、これを移動時だけアニメーションするようにします。
`PlayerController.cs` を下記のように修正してください。

```cs
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    private Rigidbody2D _rigid2D;
    private Animator　_animator;
    private const float JumpForce = 700.0f;
    private const float WalkForce = 30.0f;
    private const float MaxWalkSpeed = 2.0f;
    private const float Threshold = 0.2f;

    private void Start()
    {
        _rigid2D = GetComponent<Rigidbody2D>();
        _animator = GetComponent<Animator>();
    }

    private void Update()
    {
        var key = 0;

#if UNITY_EDITOR
        // ジャンプ
        if (Input.GetKeyDown(KeyCode.Space) && _rigid2D.velocity.y == 0)
        {
            _rigid2D.AddForce(transform.up * JumpForce);
        }

        // 左右に移動
        if (Input.GetKey(KeyCode.RightArrow)) key = 1;
        if (Input.GetKey(KeyCode.LeftArrow)) key = -1;
#else
        // ジャンプ
        if (Input.GetMouseButtonDown(0) && _rigid2D.velocity.y == 0)
        {
            _rigid2D.AddForce(transform.up * JumpForce);
        }

        // 左右に移動
        if (Input.acceleration.x > Threshold) key = 1;
        if (Input.acceleration.x < -Threshold) key = -1;
#endif

        // プレイヤーの速度
        var speedx = Mathf.Abs(_rigid2D.velocity.x);

        // スピード制限
        if (speedx < MaxWalkSpeed)
        {
            _rigid2D.AddForce(transform.right * key * WalkForce);
        }

        // 動く方向に応じて反転
        if (key != 0)
        {
            transform.localScale = new Vector3(key, 1, 1);
        }

        // プレイヤーの動きに応じてアニメーション
        _animator.speed = speedx / 2.0f;
    }
}
```

実行したら移動した時だけ、アニメーションするようになっていると思います。

## ジャンプアニメーションを追加

次にジャンプ時のアニメーションを追加していきます。やる事としては上で追加した `Walk` と同じ手順となります。

まずは Animation Clip を作成。アニメーションウインドウの `Walk` をクリックしたら、下のようなメニューが表示されますので、ここの `Create New Clip...` を選択。

![](images/201803271010.png)

Animation Clip の保存先を聞かれるので、 `Animations` フォルダを選択して、ファイル名は `Jump.anim` で保存してください。

`Jump.anim` を追加したら、アニメーションウインドウを `Jump` に切り替えて、最初のジャンプ画像を `0:00` に 2番目の画像を `0:30` に追加。
この辺の時間は後から調整できるので、後ほど調整してみてください。

![](images/201803271210.png)

## ループの設定を変更

ジャンプアニメーションはループ再生は必要ないので、ループしないように設定します。

`Animations` フォルダに先ほど追加した `Jump.anim` が入っているので、そちらを選択してインスペクターウインドウの `Loop Time` のチェックを外してください。

![](images/201803271031.png)


## アニメーションの遷移

今は `Walk` アニメーションだけ使用できるようになっていますが、これにジャンプ時に `Jump` アニメーションを再生するようにしてみます。

プロジェクトウインドウの `Animations` フォルダ内に `Player` というファイルがあるので、こちらをダブルクリックで開きます。

そしたら下のようなアニメーターウインドウが開きます。

![](images/201803271044.png)

こちらのウインドウ内の `Walk` を右クリックして `Make Transition` を選択。

![](images/201803271123.png)

その後、 `Jump` をクリックして下のように繋ぎます。

![](images/201803271126.png)

`Jump` 側も同じ作業をして、矢印が２本になるようにしてください。

![](images/201803271128.png)

`Jump` から `Walk` に向かっている矢印を選択して、インスペクターウインドウの `Settings` 内の設定を変更します。

変更箇所 | 値
:-- | :--
Eixt Time | 1
Transition Duration | 0
Transition Offset | 0

![](images/201803271136.png)

次に、アニメーターウインドウの `Parameters` タブを選択して、 `+` ボタンをクリックして `Trigger` を選択。
名前を `JumpTrigger` とします。

![](images/201803271143.png)

今度は `Walk` から `Jump` に向かっている矢印を選択して、インスペクターウインドウの設定を変更します。

変更箇所 | 値
:-- | :--
Has Exit Time | チェックを外す
Transition Duration | 0
Transition Offset | 0
Conditions | JumpTrigger

![](images/201803271152.png)

最後に `PlayerController.cs` を修正して、ジャンプ時にアニメーションを切り替えるようにします。

```cs
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    private Rigidbody2D _rigid2D;
    private Animator　_animator;
    private const float JumpForce = 700.0f;
    private const float WalkForce = 30.0f;
    private const float MaxWalkSpeed = 2.0f;
    private const float Threshold = 0.2f;

    private void Start()
    {
        _rigid2D = GetComponent<Rigidbody2D>();
        _animator = GetComponent<Animator>();
    }

    private void Update()
    {
        var key = 0;

#if UNITY_EDITOR
        // ジャンプ
        if (Input.GetKeyDown(KeyCode.Space) && _rigid2D.velocity.y == 0)
        {
            _animator.SetTrigger("JumpTrigger");
            _rigid2D.AddForce(transform.up * JumpForce);
        }

        // 左右に移動
        if (Input.GetKey(KeyCode.RightArrow)) key = 1;
        if (Input.GetKey(KeyCode.LeftArrow)) key = -1;
#else
        // ジャンプ
        if (Input.GetMouseButtonDown(0) && _rigid2D.velocity.y == 0)
        {
            _animator.SetTrigger("JumpTrigger");
            _rigid2D.AddForce(transform.up * JumpForce);
        }

        // 左右に移動
        if (Input.acceleration.x > Threshold) key = 1;
        if (Input.acceleration.x < -Threshold) key = -1;
#endif

        // プレイヤーの速度
        var speedx = Mathf.Abs(_rigid2D.velocity.x);

        // スピード制限
        if (speedx < MaxWalkSpeed)
        {
            _rigid2D.AddForce(transform.right * key * WalkForce);
        }

        // 動く方向に応じて反転
        if (key != 0)
        {
            transform.localScale = new Vector3(key, 1, 1);
        }

        // プレイヤーの動きに応じてアニメーション
        if (_rigid2D.velocity.y == 0)
        {
            _animator.speed = speedx / 2.0f;
        }
        else
        {
            _animator.speed = 1.0f;
        }
    }
}
```

こちらの修正が終わったら実行してみてください。上手くったらジャンプ時にアニメーションが切り替わるようになっています。

---

lesson7が終わった段階のプロジェクト

https://github.com/kunitoku/ActionGame/tree/11c081428b2f0979862307d9ef2fda4e13d99ba5