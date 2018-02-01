`ReactiveTextureObject2D` は、`OnUpdate` などのイベントが発生した際に実行する処理を登録することのできる `TextureObject2D` です。

`ReactiveTextureObject2D` は `Altseed.Reactive.Object` パッケージに含まれています。

# メンバー

|名前|解説|
|---|---|
|OnUpdateEvent|このオブジェクトが更新されるときに呼ばれるイベントを登録できます。|
|OnDisposeEvent|このオブジェクトが破棄されるときに呼ばれるイベントを登録できます。|
|OnAddedEvent|このオブジェクトがレイヤーに登録されたときに呼ばれるイベントを登録できます。|
|OnRemovedEvent|このオブジェクトがレイヤーから登録解除されたときに呼ばれるイベントを登録できます。|
|AddDisposable|`IDisposable` をこのオブジェクトに登録して、このオブジェクトが破棄されるときに一緒に破棄されるようにします。|

# サンプルコード1

`ReactiveTextureObject2D` を使うと、クラスを作らなくても `OnUpdate` イベントの発生時に処理を実行することができます。

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        asd.Engine.Initialize("ReactiveTextureObject2DTest", 640, 480, new asd.EngineOption());

        // ReactiveTextureObject2Dを生成
        var obj = new Altseed.Reactive.Object.ReactiveTextureObject2D();
        obj.Position = new asd.Vector2DF(10, 10);
        obj.Texture = asd.Engine.Graphics.CreateTexture2D("Resources/Heart.png");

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
![実行結果](../images/ReactiveTextureObject2D.gif)

## 解説

以下の部分で、`OnUpdate` イベントの発生時に行う処理を登録しています。

```csharp
obj.OnUpdateEvent
    .Subscribe(x => obj.Position += new asd.Vector2DF(1, 0));
```

`ReactiveTextureObject2D.OnUpdateEvent` は `IObservable<float>` 型のプロパティで、`Subscribe` メソッドを呼び出すことによって `OnUpdate` イベントが発生したときに呼ばれる関数を登録することができます。

`Subscribe` メソッドは引数として関数を受け取ります。ここでは、以下の[ラムダ式](http://ufcpp.net/study/csharp/sp3_lambda.html)によって無名の関数をこの場で作っています。

```csharp
x => obj.Position += new asd.Vector2DF(1, 0)
```

このラムダ式は、`obj` オブジェクトを右に少しづつ動かすための関数を作っています。これが `OnUpdate` ごとに呼ばれることで、オブジェクトが右に動く挙動を実現しています。

# サンプルコード2

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        asd.Engine.Initialize("ReactiveObjectsEventsTest", 640, 480, new asd.EngineOption());

        // ReactiveTextureObject2Dを生成
        var obj = new Altseed.Reactive.Object.ReactiveTextureObject2D();
        obj.Position = new asd.Vector2DF(10, 10);
        obj.Texture = asd.Engine.Graphics.CreateTexture2D("Resources/Heart.png");

        // このオブジェクトがUpdateされるときに呼ばれる関数を登録
        obj.OnUpdateEvent
            .Subscribe(x => obj.Position += new asd.Vector2DF(1, 0));

        // このオブジェクトがレイヤーに追加されるときに呼ばれる関数を登録
        obj.OnAddedEvent
            .Subscribe(x => Console.WriteLine("Object added."));

        // このオブジェクトがレイヤーから削除されるときに呼ばれる関数を登録
        obj.OnRemovedEvent
            .Subscribe(x => Console.WriteLine("Object removed."));

        // このオブジェクトが破棄されるときに呼ばれる関数を登録
        obj.OnDisposeEvent
            .Subscribe(x => Console.WriteLine("Object disposed."));

        asd.Engine.AddObject2D(obj);	// レイヤーにオブジェクトを追加
        asd.Engine.RemoveObject2D(obj);	// レイヤーからオブジェクトを削除
        asd.Engine.AddObject2D(obj);	// レイヤーにオブジェクトを再度追加
        obj.Dispose();					// オブジェクトを破棄

        while (asd.Engine.DoEvents())
        {
            asd.Engine.Update();
        }

        asd.Engine.Terminate();
    }
}
```

## 実行結果

コンソールに以下が出力されます。

```
Object added.
Object removed.
Object added.
Object disposed.
```