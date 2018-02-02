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

`ReactiveTextureObject2D` を使うと、継承したクラスを作らなくても `OnUpdate` イベントの発生時に処理を実行することができます。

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
![実行結果](images/ReactiveTextureObject2D.gif)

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

`OnUpdate` 以外のイベントにも関数を登録することができます。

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

# サンプルコード3

`IDisposable` をオブジェクトに登録して、オブジェクトが破棄されるときに一緒に破棄されるように設定することができます。

```csharp
using Altseed.Reactive.Object;
using asd;
using System;
using System.Reactive.Linq;

class Program
{
    static void Main(string[] args)
    {
        Engine.Initialize("CompositeDisposableTest", 640, 480, new EngineOption());
        
        // ReactiveTextureObject2D をインスタンス化する。
        var obj = new ReactiveTextureObject2D();
        obj.Texture = Engine.Graphics.CreateTexture2D("Resources/Heart.png");
        obj.Position = new Vector2DF(10, 10);
        Engine.AddObject2D(obj);

        var target = new TextureObject2D();
        target.Texture = Engine.Graphics.CreateTexture2D("Resources/Heart.png");
        target.Position = new Vector2DF(10, 100);
        Engine.AddObject2D(target);

        // 0.25秒ごとに target オブジェクトを右に移動する。
        // obj が破棄されると停止する。
        Observable.Interval(TimeSpan.FromSeconds(0.25))
            .Subscribe(x => target.Position += new Vector2DF(20, 0))
            .AddTo(obj);

        while (Engine.DoEvents())
        {
            // Enter を押すと obj オブジェクトを破棄
            if (Engine.Keyboard.GetKeyState(Keys.Enter) == KeyState.Push)
            {
                obj.Dispose();
            }

            Engine.Update();
        }

        Engine.Terminate();
    }
}
```

## 実行結果

上にあるオブジェクト(`obj`)がEnterキーを押すことで破棄されると、下にあるオブジェクト(`target`)の動きが止まります。

![実行結果](images/CompositeDisposableTest.gif)

## 解説

以下の行は、Rxの機能である**ストリーム**を作成し、ストリームに関数を登録し、`obj` オブジェクトと一緒に削除されるように設定する、という一連の処理を実行しています。

```csharp
Observable.Interval(TimeSpan.FromSeconds(0.25))
    .Subscribe(x => target.Position += new Vector2DF(20, 0))
    .AddTo(obj);
```

順を追って説明します。まず1行目は、登録した関数を0.25秒ごとに呼び出すストリームを生成しています。

```csharp
Observable.Interval(TimeSpan.FromSeconds(0.25))
```

2行目は、このストリームに関数を登録しています。ここでは、`target` オブジェクトを右に移動させる処理を登録しています。

```csharp
.Subscribe(x => target.Position += new Vector2DF(20, 0))
```

3行目は、`obj` オブジェクトが破棄されたときに、前述の処理で登録した関数を登録解除する設定を行っています。

```csharp
.AddTo(obj);
```

この `AddTo` に関してさらに説明します。まず、2行目の `Subscribe` メソッドは、戻り値として `IDisposable` 型のインスタンスを返します。`IDisposable` 型は `Dispose` メソッドを持ち、`Dispose` メソッドを呼び出すと対応する `Subscribe` メソッドで登録した関数を登録解除することができます。

`Altseed.Reactive.Object` が `IDisposable` に対して提供している[拡張メソッド](http://ufcpp.net/study/csharp/sp3_extension.html)が `AddTo` メソッドです。この設定をすることにより、`obj` オブジェクトが破棄されたときに `IDisposable` インスタンスの `Dispose` メソッドが呼び出されます。`IDisposable` 型はストリームへの関数の登録以外の場面でも登場しますが、今回の例ならストリームへの関数の登録を解除します。