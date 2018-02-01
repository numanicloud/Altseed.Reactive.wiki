`ReactiveLayer2D` は、`OnUpdating` などのイベントが発生した際に実行する処理を登録することのできる `Layer2D` です。

`ReactiveLayer2D` は `Altseed.Reactive.Object` パッケージに含まれています。

# メンバー

|名前|解説|
|---|---|
|OnAddedEvent|このレイヤーがシーンに登録されたときに実行する関数を登録できます。|
|OnRemovedEvent|このレイヤーがシーンから登録解除されたときに実行する関数を登録できます。|
|OnUpdatingEvent|このレイヤーが更新される直前に実行する関数を登録できます。|
|OnUpdatedEvent|このレイヤーが更新された直後に実行する関数を登録できます。|
|OnDisposeEvent|このレイヤーが破棄されるときに実行する関数を登録できます。|
|AddDisposable|`IDisposable` をこのレイヤーに登録して、このレイヤーが破棄されるときに一緒に破棄されるようにします。|

# サンプルコード

```csharp
using System;

class ReactiveLayer2DTest
{
    public void Run()
    {
        asd.Engine.Initialize("ReactiveLayer2DTest", 640, 480, new asd.EngineOption());

        // シーン・レイヤー・オブジェクトを設定
        var scene = new asd.Scene();
        // ReactiveLayer2D をインスタンス化
        var layer = new Altseed.Reactive.Object.ReactiveLayer2D();
        var obj = new asd.TextureObject2D()
        {
            Texture = asd.Engine.Graphics.CreateTexture2D("Resources/Heart.png"),
            Position = new asd.Vector2DF(10, 10),
        };
        asd.Engine.ChangeScene(scene);
        scene.AddLayer(layer);
        layer.AddObject(obj);

        // レイヤーが更新される直前に実行する関数を登録する。
        layer.OnUpdatingEvent
            .Subscribe(x => obj.Position += new asd.Vector2DF(0, 1));

        // レイヤーが更新された直後に実行する関数を登録する。
        layer.OnUpdatedEvent
            .Subscribe(x => obj.Position += new asd.Vector2DF(1, 0));

        asd.Engine.CaptureScreenAsGifAnimation("Output/ReactiveLayer2DTest.gif", 60, 0.5f, 0.5f);

        while (asd.Engine.DoEvents())
        {
            asd.Engine.Update();
        }

        asd.Engine.Terminate();
    }
}
```

## 実行結果

![実行結果](images/ReactiveLayer2DTest.gif)

## 解説

次の部分で、レイヤーの `OnUpdating` イベントに関数を登録しています。`OnUpdatingEvent` は `IObservable<long>` 型のプロパティで、`Subscribe` メソッドを呼び出すことでイベント発生時に実行する関数を登録することができます。

```csharp
// レイヤーが更新される直前に実行する関数を登録する。
layer.OnUpdatingEvent
    .Subscribe(x => obj.Position += new asd.Vector2DF(0, 1));
```

ここでは、以下の[ラムダ式](http://ufcpp.net/study/csharp/sp3_lambda.html)を用いて、オブジェクトを下に動かす無名の関数をこの場で作っています。

```csharp
x => obj.Position += new asd.Vector2DF(0, 1)
```

そして、`OnUpdated` イベントにも同様に関数を登録しています。下と右に毎フレーム移動させる処理を実行するので、画像は右下へ移動していきます。