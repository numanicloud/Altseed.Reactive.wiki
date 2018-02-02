
`KeyboardController` を使用することによって、キーボードのキー入力とゲーム中の操作の対応づけを簡潔に管理することができます。キーコンフィグ機能をサポートする手段としても利用することができます。

# メンバー

|名前|解説|
|---|---|
|BindKey|キーボードのキーとゲーム中の操作を対応付けます。|
|BindDirection|キーボードの十字キーとゲーム中の操作を一括して対応付けます。|
|GetState|指定した操作に対応するキーがどのような状態なのかを取得します。|
|Keys|何らかのキーに対応付けられている操作のコレクションを取得します。|

# サンプルコード

```csharp
class Program
{
    // 操作を表す列挙体
    enum Control
    {
        Left, Right, Jump, Attack
    }

    // 文字列オブジェクトを作成するヘルパー関数
    private static asd.TextObject2D CreateLabel(string name, float y, asd.Font font)
    {
        return new asd.TextObject2D
        {
            Text = name,
            Font = font,
            Position = new asd.Vector2DF(10, y),
        };
    }

    static void Main(string[] args)
    {
        asd.Engine.Initialize("KeyboardInputTest", 640, 480, new asd.EngineOption());

        var font = asd.Engine.Graphics.CreateDynamicFont("", 32, new asd.Color(255, 255, 255), 0, new asd.Color(0, 0, 0));

        // 文字列オブジェクトを生成しておく
        var left = CreateLabel("Left", 10, font);
        var right = CreateLabel("Right", 40, font);
        var jump = CreateLabel("Jump", 70, font);
        var attack = CreateLabel("Attack", 100, font);
        asd.Engine.AddObject2D(left);
        asd.Engine.AddObject2D(right);
        asd.Engine.AddObject2D(jump);
        asd.Engine.AddObject2D(attack);

        // コントローラーを初期化
        var input = new Altseed.Reactive.Input.KeyboardController<Control>();

        // 操作とキーを結びつける
        input.BindKey(asd.Keys.Left, Control.Left);		// 左キーを左移動に結びつける
        input.BindKey(asd.Keys.Right, Control.Right);	// 右キーを右移動に結びつける
        input.BindKey(asd.Keys.Z, Control.Jump);		// Z キーをジャンプに結びつける
        input.BindKey(asd.Keys.X, Control.Attack);      // X キーを攻撃に結びつける

        while (asd.Engine.DoEvents())
        {
            // 押しているキーに対応づいた文字列だけを表示する
            left.IsDrawn = input.GetState(Control.Left) == Reactive.Input.InputState.Hold;
            right.IsDrawn = input.GetState(Control.Right) == Reactive.Input.InputState.Hold;
            jump.IsDrawn = input.GetState(Control.Jump) == Reactive.Input.InputState.Hold;
            attack.IsDrawn = input.GetState(Control.Attack) == Reactive.Input.InputState.Hold;

            asd.Engine.Update();
        }

        asd.Engine.Terminate();
    }
}
```

## 実行結果

キーボードの押されたキーに対応した文字列が表示されます。

![実行結果](images/KeyboardInputTest.gif)

## 解説

アクションゲームでいうジャンプなどの操作とキーボードのキーの対応付けは、ゲーム制作中に変更になる可能性があります。その場合、操作に関する判定をしている部分をプログラムから探し出し、対応付けたキーを変更しなければなりません。また、キーコンフィグ機能を搭載する場合、操作の判定はより煩雑なものになるでしょう。`KeyboardController` は、そういった要望に応えるクラスです。

サンプルコードの解説ですが、まず `KeyboardController` は「操作を表現する型」を要求しますので、その型を用意しておきます。`int` 型で操作のIDを表現するのも簡単で良いですが、コードを読みやすくするためには列挙型を用意するのがおすすめです。以下のコードで、このプログラムで使われることを想定した「操作を表現する型」を定義します。

```csharp
enum Control
{
    Left, Right, Jump, Attack
}
```

そして、その操作を表現する型を[型引数](http://ufcpp.net/study/csharp/sp2_generics.html)にして、`KeyboardController` クラスをインスタンス化します。

```csharp
var input = new Altseed.Reactive.Input.KeyboardController<Control>();
```

その次の部分は、`BindKey` メソッドを用いて実際に操作とキーを対応付けている部分です。`BindKey` メソッドの第１引数はAltseedで使われているキーボードのキーを表す列挙子です。第２引数は我々ユーザーが定義した「操作を表現する型」の値です。

```csharp
input.BindKey(asd.Keys.Left, Control.Left);
input.BindKey(asd.Keys.Right, Control.Right);
input.BindKey(asd.Keys.Z, Control.Jump);
input.BindKey(asd.Keys.X, Control.Attack);
```

ここでは、

* 左キーを左移動操作に
* 右キーを右移動操作に
* Zキーをジャンプ操作に
* Xキーを攻撃操作に

対応付けています。

そしてメインループ内の次の部分は、キーが押されているかどうかを実際に判定している部分です。`GetState` メソッドを使うときは、我々ユーザーが定義した「操作を表現する型」の値で判定対象のキーを指定します。この行では、ジャンプ操作が入力されているかどうかを判定しています。

```csharp
jump.IsDrawn = input.GetState(Control.Jump) == Reactive.Input.InputState.Hold;
```

もし、`KeyboardController` を使わない場合、この部分は次のようになるでしょう。

```csharp
jump.IsDrawn = asd.Engine.Keyboard.GetKeyState(asd.Keys.Z) == asd.KeyState.Hold;
```

`KeyboardController` を使う場合とどう違うでしょうか？例えば、`KeyboardController` を使わない場合ではジャンプ操作に対応づけるキーが変更された場合、このコードも変更の対象となります。もしこのコードのような判定を複数箇所でしている場合、すべての箇所を探して修正する必要があります。`KeyboardController` を使う場合では、操作に対応づいたキーが変更されたときに修正すべき部分は常に一箇所、つまり `BindKey` メソッドを呼び出している部分のみです。

また、ゲームがキーコンフィグ機能をサポートする場合、そもそも上記のコードのような書き方はできません。おそらく、`KeyboardController` が内部でしているようなことを書くことになるでしょう。