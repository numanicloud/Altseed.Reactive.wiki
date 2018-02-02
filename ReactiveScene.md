`ReactiveScene` は、`OnUpdating` などのイベントが発生した際に実行する処理を登録することのできる `Scene` です。

`ReactiveScene` は `Altseed.Reactive.Object` パッケージに含まれています。

# メンバー

|名前|解説|
|---|---|
|OnRegisteredEvent|このシーンがエンジンに登録されたときに呼び出される関数を登録できます。|
|OnStartUpdatingEvent|このシーンの更新が開始したら呼び出される関数を登録できます。|
|OnTransitionFinishedEvent|このシーンへの遷移が完了したら呼び出される関数を登録できます。|
|OnTransitionBeginEvent|このシーンからの遷移が開始したら呼び出される関数を登録できます。|
|OnStopUpdatingEvent|このシーンの更新が停止したら呼び出される関数を登録できます。|
|OnUnregisteredEvent|このシーンがエンジンから登録解除されたら呼ばれる関数を登録できます。|
|OnUpdatingEvent|このシーンの更新の直前に呼ばれる関数を登録できます。|
|OnUpdatedEvent|このシーンの更新の直後に呼ばれる関数を登録できます。|
|OnDisposeEvent|このシーンが破棄されるときに呼ばれる関数を登録できます。|
|AddDisposable|`IDisposable` をこのシーンに登録して、このシーンが破棄されるときに一緒に破棄されるようにします。|

# サンプルコード

`ReactiveScene` を使うと、継承したクラスを作らなくても `OnUpdating`, `OnUpdated` イベントの発生時に処理を実行することができます。

```csharp
using System;

class Program
{
    // メッセージ文字列のオブジェクトを生成する
    private static asd.TextObject2D CreateMessage(string message, float y, asd.Font font)
    {
        return new asd.TextObject2D
        {
            Position = new asd.Vector2DF(10, y),
            Font = font,
            Text = message,
        };
    }

    // 指定したレイヤー全てにメッセージ文字列のオブジェクトを追加する
    private static void AddMessageToLayers(string message,
        float y,
        asd.Font font,
        params asd.Layer2D[] layers)
    {
        foreach (var item in layers)
        {
            var obj = CreateMessage(message, y, font);
            item.AddObject(obj);
        }
    }

    static void Run()
    {
        asd.Engine.Initialize("ReactiveSceneTest", 640, 480, new asd.EngineOption());

        // ReactiveSceneクラスのインスタンスを作成する
        // 遷移前のシーン
        // レイヤーやオブジェクトも設定する
        var scene1 = new Altseed.Reactive.Object.ReactiveScene();
        var layer1 = new asd.Layer2D();
        var obj1 = new asd.TextureObject2D()
        {
            Position = new asd.Vector2DF(100, 100),
            Texture = asd.Engine.Graphics.CreateTexture2D("Resources/Scene1.png"),
        };
        scene1.AddLayer(layer1);
        layer1.AddObject(obj1);
        
        // 遷移先のシーン
        var scene2 = new Altseed.Reactive.Object.ReactiveScene();
        var layer2 = new asd.Layer2D();
        var obj2 = new asd.TextureObject2D()
        {
            Position = new asd.Vector2DF(100, 100),
            Texture = asd.Engine.Graphics.CreateTexture2D("Resources/Scene2.png"),
        };
        scene2.AddLayer(layer2);
        layer2.AddObject(obj2);

        // 遷移前のシーンを現在のシーンとして登録しておく
        asd.Engine.ChangeScene(scene1);

        // フォントを生成(メッセージ文字列を使うため)
        var font = asd.Engine.Graphics.CreateDynamicFont("", 32, new asd.Color(255, 255, 255), 0, new asd.Color(0, 0, 0));

        // 遷移前のシーンからの遷移が開始したら呼ばれる関数を登録する。
        // 関数内ではメッセージ文字列オブジェクトを生成してレイヤーに追加している
        scene1.OnTransitionBeginEvent
            .Subscribe(x => AddMessageToLayers("遷移開始", 10, font, layer1, layer2));

        // 遷移前のシーンの更新が停止したら呼ばれる関数を登録する。
        scene1.OnStopUpdatingEvent
            .Subscribe(x => AddMessageToLayers("更新停止", 40, font, layer1, layer2));

        // 遷移前のシーンがエンジンから登録解除されたら呼ばれる関数を登録する。
        scene1.OnUnregisteredEvent
            .Subscribe(x => AddMessageToLayers("登録解除", 70, font, layer1, layer2));

        // 遷移先のシーンがエンジンに登録されたら呼ばれる関数を登録する。
        scene2.OnRegisteredEvent
            .Subscribe(x => AddMessageToLayers("登録", 100, font, layer1, layer2));

        // 遷移先のシーンの更新が開始したら呼ばれる関数を登録する。
        scene2.OnStartUpdatingEvent
            .Subscribe(x => AddMessageToLayers("更新開始", 130, font, layer1, layer2));

        // 遷移先のシーンへの遷移が完了したら呼ばれる関数を登録する。
        scene2.OnTransitionFinishedEvent
            .Subscribe(x => AddMessageToLayers("遷移完了", 160, font, layer1, layer2));

        asd.Engine.CaptureScreenAsGifAnimation("Output/ReactiveSceneTest.gif", 90, 0.5f, 0.5f);

        while (asd.Engine.DoEvents())
        {
            if (asd.Engine.Keyboard.GetKeyState(asd.Keys.Enter) == asd.KeyState.Push)
            {
                asd.Engine.ChangeSceneWithTransition(scene2, new asd.TransitionFade(1, 1));
            }

            asd.Engine.Update();
        }

        asd.Engine.Terminate();
    }
}
```

## 実行結果

![実行結果](images/ReactiveSceneTest.gif)

## 解説

このサンプルでは、2つのシーン(`scene1`と`scene2`)の間を遷移し、その際に遷移によって発生したイベントをメッセージで表示しています。

まずこの部分で、記述を簡潔にするためのメソッドを定義しています。

```csharp
// メッセージ文字列のオブジェクトを生成する
private static asd.TextObject2D CreateMessage(string message, float y, asd.Font font)
{
    return new asd.TextObject2D
    {
        Position = new asd.Vector2DF(10, y),
        Font = font,
        Text = message,
    };
}

// 指定したレイヤー全てにメッセージ文字列のオブジェクトを追加する
private static void AddMessageToLayers(string message,
    float y,
    asd.Font font,
    params asd.Layer2D[] layers)
{
    foreach (var item in layers)
    {
        var obj = CreateMessage(message, y, font);
        item.AddObject(obj);
    }
}
```

`AddMessageToLayers` を呼び出すことで、複数のレイヤーに一度にメッセージのオブジェクトを追加することができるようにしています。複数のレイヤーに同時に追加するのは、メッセージが遷移前のシーンにも遷移後のシーンにも表示されるようにするためです。

`Main` 関数の中では、`asd.Engine.Initialize` のあと、まずシーン・レイヤー・オブジェクトを用意しています。`scene1`の中に`layer1`を登録し、`layer1`の中に`obj1`を登録しています。そしてもう一方のシーンである`scene2`の中に`layer2`を登録し、`layer2`の中に`obj2`を登録しています。

そして次の部分で、シーンのイベントに関数を登録しています。`OnTransitionBeginEvent` は `IObservable<Unit>` 型のプロパティで、`Subscribe` メソッドを呼び出すことでイベントに関数を登録することができます。

```csharp
// 遷移前のシーンからの遷移が開始したら呼ばれる関数を登録する。
// 関数内ではメッセージ文字列オブジェクトを生成してレイヤーに追加している
scene1.OnTransitionBeginEvent
    .Subscribe(x => AddMessageToLayers("遷移開始", 10, font, layer1, layer2));
```

ここでは以下の[ラムダ式](http://ufcpp.net/study/csharp/sp3_lambda.html)で、レイヤーにメッセージを追加する処理を実行しています。呼び出している `AddMessageToLayers` メソッドは、先ほど説明した補助用のメソッドです。

```csharp
x => AddMessageToLayers("遷移開始", 10, font, layer1, layer2)
```

そして、`OnStopUpdatingEvent`, `OnUnregisteredEvent`, `OnRegisteredEvent`, `OnStartUpdatingEvent`, `OnTransitionFinishedEvent` といったイベントにも同様に関数を登録しています。結果として、各イベントが起きたことを文字列で表示する処理を実現しています。