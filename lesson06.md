# プレイヤーの操作

プレイヤーが重力にしたがって落ちるところまで出来たので、次はキーボードのスペースを押したらジャンプ、左右を押したら移動する処理を追加していきます。それとスマホでも操作できるようにしたいと思います。

## スクリプトの追加

プロジェクトウインドウ内で右クリックして、 `Create > C# Script` を選択して、ファイル名を `PlayerController` にする。

![](images/201803261117.png)

`PlayerController` をダブルクリックして、ファイルを開き、下記のコードを追加。

```cs
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    private Rigidbody2D _rigid2D;
    private const float JumpForce = 700.0f;

    private void Start()
    {
        _rigid2D = GetComponent<Rigidbody2D>();
    }

    private void Update()
    {
        // ジャンプ
        if (Input.GetKeyDown(KeyCode.Space) && _rigid2D.velocity.y == 0)
        {
            _rigid2D.AddForce(transform.up * JumpForce);
        }
    }
}
```

## プレイヤーにスクリプトをアタッチ

プロジェクトウインドウの `PlayerController` を選択して、 ヒエラルキーウインドウの `Player` にドラック＆ドロップしてください。

![](images/201803261146.png)

![](images/201803261156.png)

アタッチできたら、実行して確認してみてください。 `Space` キーでジャンプできるようになっていると思います。


## プレイヤーの重力を調整

ジャンプした時に、重力がかかっておらず、メリハリがないので、プレイヤーの重量を調整します。

ヒエラルキーウインドウの `Player` を選択して、インスペクターウィンドウ の `Gravity Scale` を `3` に変更する。再度実行して、どのようになったのか確認してみてください。

![](images/201803261208.png)

## プレイヤーを左右に移動

次に左右キーを押した時に、プレイヤーが移動するようにします。下記のようにコードを修正してください。修正後に実行したら左右に移動できるようになっていると思います。

```cs
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    private Rigidbody2D _rigid2D;
    private const float JumpForce = 700.0f;
    private const float WalkForce = 30.0f;
    private const float MaxWalkSpeed = 2.0f;

    private void Start()
    {
        _rigid2D = GetComponent<Rigidbody2D>();
    }

    private void Update()
    {
        // ジャンプ
        if (Input.GetKeyDown(KeyCode.Space) && _rigid2D.velocity.y == 0)
        {
            _rigid2D.AddForce(transform.up * JumpForce);
        }

        // 左右に移動
        var key = 0;
        if (Input.GetKey(KeyCode.RightArrow)) key = 1;
        if (Input.GetKey(KeyCode.LeftArrow)) key = -1;

        // プレイヤーの速度
        var speedx = Mathf.Abs(_rigid2D.velocity.x);

        // スピード制限
        if (speedx < MaxWalkSpeed) {
            _rigid2D.AddForce(transform.right * key * WalkForce);
        }

        // 動く方向に応じて反転
        if (key != 0) {
            transform.localScale = new Vector3(key, 1, 1);
        }
    }
}
```

## スマホ対応

今はスペースキーでジャンプ、左右キーで移動できますが、スマホだと操作できないので、コードを修正して、スマホの画面をタップしたらジャンプ、傾けたら左右に移動できるようにします。

```cs
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    private Rigidbody2D _rigid2D;
    private const float JumpForce = 700.0f;
    private const float WalkForce = 30.0f;
    private const float MaxWalkSpeed = 2.0f;
    private const float Threshold = 0.2f;

    private void Start()
    {
        _rigid2D = GetComponent<Rigidbody2D>();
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
    }
}
```

---

lesson6が終わった段階のプロジェクト

https://github.com/kunitoku/ActionGame/tree/5b963589630611e5c25096d302ecbcfb770ae2f0