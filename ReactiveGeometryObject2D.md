`ReactiveGeometryObject2D` は、`OnUpdate` などのイベントが発生した際に実行する処理を登録することのできる `GeometryObject2D` です。

`ReactiveGeometryObject2D` は `Altseed.Reactive.Object` パッケージに含まれています。

# メンバー

|名前|解説|
|---|---|
|OnUpdateEvent|このオブジェクトが更新されるときに呼ばれるイベントを登録できます。|
|OnDisposeEvent|このオブジェクトが破棄されるときに呼ばれるイベントを登録できます。|
|OnAddedEvent|このオブジェクトがレイヤーに登録されたときに呼ばれるイベントを登録できます。|
|OnRemovedEvent|このオブジェクトがレイヤーから登録解除されたときに呼ばれるイベントを登録できます。|
|AddDisposable|`IDisposable` をこのオブジェクトに登録して、このオブジェクトが破棄されるときに一緒に破棄されるようにします。|

# サンプルコード

`ReactiveGeometryObject2D` を使うと、継承したクラスを作らなくても `OnUpdate` イベントの発生時に処理を実行することができます。

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        asd.Engine.Initialize("ReactiveTextureObject2DTest", 640, 480, new asd.EngineOption());

        // ReactiveGeometryObject2Dを生成
        var obj = new Altseed.Reactive.Object.ReactiveGeometryObject2D();
        obj.Position = new asd.Vector2DF(10, 10);
        obj.Shape = new asd.RectangleShape()
        {
            DrawingArea = new asd.RectF(0, 0, 50, 100),
        };

        // このオブジェクトがUpdateされるときに呼ばれる関数を登録
        // 関数内では、オブジェクトの位置を動かしている
        obj.OnUpdateEvent
            .Subscribe(x => obj.Position += new asd.Vector2DF(1, 0));

        asd.Engine.AddObject2D(obj);

        while (asd.Engine.DoEvents())
        {
            asd.Engine.Update();
        }

        asd.Engine.Terminate();
    }
}
```

## 実行結果

![実行結果](images/ReactiveGeometryObject2DTest.gif)

## 解説

[ReactiveTextureObject2Dのサンプル](ReactiveTextureObject2D) の解説をご覧ください。