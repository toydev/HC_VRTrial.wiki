## 1. 概要
キーボード、マウス、ゲームパッド、タッチ、VRなど、さまざまな入力デバイスからのイベントを扱うための拡張性とカスタマイズ性を持った入力システムである。
HMD や VR コントローラーのトラッキングの前提となっているっぽい（未確認）。

----

## 2. ディレクトリ毎の分析と対応
### InputSystem/Plugins 配下
プリプロセッサにより Plugins 配下のビルドを制御している。
OpenXR 対応に必要な最小限の条件付きコンパイルシンボルを検討する必要がある（後述）。
検討に当たって以下の実装が全体の外観に役に立つ。

- InputSystem/InputSystem.cs
```C#:InputSystem/InputSystem.cs
#if !UNITY_DISABLE_DEFAULT_INPUT_PLUGIN_INITIALIZATION
        private static void PerformDefaultPluginInitialization()
        {
            UISupport.Initialize();

            #if UNITY_EDITOR || UNITY_STANDALONE || UNITY_WSA || UNITY_ANDROID || UNITY_IOS || UNITY_TVOS
            XInputSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_STANDALONE || UNITY_PS4 || UNITY_PS5 || UNITY_WSA || UNITY_ANDROID || UNITY_IOS || UNITY_TVOS
            DualShockSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_STANDALONE || UNITY_WSA
            HIDSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_ANDROID
            Android.AndroidSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_IOS || UNITY_TVOS
            iOS.iOSSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_STANDALONE_OSX
            OSX.OSXSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_WEBGL
            WebGL.WebGLSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_STANDALONE_OSX || UNITY_STANDALONE_WIN || UNITY_WSA
            Switch.SwitchSupportHID.Initialize();
            #endif

            #if UNITY_INPUT_SYSTEM_ENABLE_XR && (ENABLE_VR || UNITY_GAMECORE) && !UNITY_FORCE_INPUTSYSTEM_XR_OFF
            XR.XRSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_STANDALONE_LINUX
            Linux.LinuxSupport.Initialize();
            #endif

            #if UNITY_EDITOR || UNITY_ANDROID || UNITY_IOS || UNITY_TVOS || UNITY_WSA
            OnScreen.OnScreenSupport.Initialize();
            #endif

            #if (UNITY_EDITOR || UNITY_STANDALONE) && UNITY_ENABLE_STEAM_CONTROLLER_SUPPORT
            Steam.SteamSupport.Initialize();
            #endif

            #if UNITY_EDITOR
            UnityRemoteSupport.Initialize();
            #endif
        }

#endif // UNITY_DISABLE_DEFAULT_INPUT_PLUGIN_INITIALIZATION
```

### InputSystem/Plugins/PlayerInput 配下
このプラグインは入力をイベントとして扱うことをサポートするもので、
入力を BroadcastMessage および SendMessage を使ってのメソッド呼び出しに結びつける役割を持っていると思われる。

BroadcastMessage および SendMessage で送信するデータが UnityEngine.InputSystem.InputValue というマネージドコードのインスタンスであるため動かない可能性が高い。

これは UnityEditor で入力を MonoBehaviour のメソッドにバインドして使うといった類の高レベルの機能と考えられ必須ではないので削除する。

どうしても必要な場合は C# のデリゲートやイベントによる低レベル実装で置き換える。これを使って定義する必要のある追加のイベントがあるとしたらそれはマネージドコード上で動くものであるためこの対応で十分であると想像する。

### InputSystem/Devices/Remote 配下
シリアライズ周りのコンパイルを通すのが難しそう。MOD には無関係な実装であるため取り込みをスキップする。

使っている実装が以下の通り二か所あるのでコメントアウトする。

- InputSystem/InputSystem.cs
```C#:InputSystem/InputSystem.cs
        public static InputRemoting remoting => s_Remote;
        // ...
        internal static InputRemoting s_Remote;
```

----

## 3. コンパイルシンボルの決定
InputSystem/Plugins 配下のディレクトリ分析にてプラグインに関連したプリプロセッサの実装があることがわかった。その他、Unity でよくある Unity のバージョンに関連するプリプロセッサの実装がある。「#if」キーワードで全体を概観した上で条件付きコンパイルシンボルを以下の通りとした。

```
UNITY_2019_3_OR_NEWER;UNITY_2021_2_OR_NEWER;UNITY_2021_3_OR_NEWER;UNITY_INPUT_SYSTEM_ENABLE_XR;ENABLE_VR
```

----

## 4. 属性クラスの対応
IL2CPP のネイティブコード上ではマネージドコードに設定した属性クラスは処理されない。IL2CPP 上メタデータとして属性クラスに相当する情報があるのではと想像しているが、私は BepInEx でそれを設定する方法についての知識を持ち合わせていない。

一方で ビルド／UnityEditor／シリアライズ／表明などに関連する属性クラスは MOD の文脈においては不要なのでコメントアウトしてよい。

Il2CppInterop により変換された属性クラスは一般的な System.Attribute の派生から Il2CppSystem.Attribute の派生となり属性クラスとして機能せず使うとコンパイルエラーになるため、コンパイルエラーを目印に属性クラスの問題に対処していく。

|属性クラス|対応|補足|
|----|----|----|
|AddComponentMenu|コメントアウト|UnityEditor 系|
|ExecuteInEditMode|コメントアウト|UnityEditor 系|
|FormerlySerializedAs|コメントアウト|シリアライズ系|
|HideInInspector|コメントアウト|UnityEditor 系|
|HelpURL|コメントアウト|UnityEditor 系|
|Min|コメントアウト|表明系|
|InputControl|後述|InputSystem の主要機能に関連|
|Preserve|コメントアウト|ビルド系|
|RuntimeInitializeOnLoadMethod|後述|動作に関連|
|SerializeField|コメントアウト|シリアライズ系|
|Tooltip|コメントアウト|UnityEditor 系|

### 属性クラス: InputControl
com.unity.xr.openxr に使っている箇所が多数存在する（確認済み）。

以下がリフレクションを使って属性クラスを参照している箇所である。

- InputBindingComposite.GetExpectedControlLayoutName
- InputBindingComposite.GetPartNames
- InputControlLayout.AddControlItemsFromMembers

断言できるところまで詳しく調査していないが OpenXR に関係しそうな UnityEngine.InputSystem.XR.XRLayoutBuilder から辿って使っている可能性高い。

System.Attribute の派生で切り替えて、属性クラスとして機能させる方針とする。

### 属性クラス: RuntimeInitializeOnLoadMethod(loadType: RuntimeInitializeLoadType.SubsystemRegistration)
関連するコードは以下の通り。
- InputSystem/InputSystem.cs
```C#:InputSystem/InputSystem.cs
        static InputSystem()
        {
            #if UNITY_EDITOR
            InitializeInEditor();
            #else
            InitializeInPlayer();
            #endif
        }

        ////FIXME: Unity is not calling this method if it's inside an #if block that is not
        ////       visible to the editor; that shouldn't be the case
        [RuntimeInitializeOnLoadMethod(loadType: RuntimeInitializeLoadType.SubsystemRegistration)]
        private static void RunInitializeInPlayer()
        {
            // We're using this method just to make sure the class constructor is called
            // so we don't need any code in here. When the engine calls this method, the
            // class constructor will be run if it hasn't been run already.

            // IL2CPP has a bug that causes the class constructor to not be run when
            // the RuntimeInitializeOnLoadMethod is invoked. So we need an explicit check
            // here until that is fixed (case 1014293).
            #if !UNITY_EDITOR
            if (s_Manager == null)
                InitializeInPlayer();
            #endif
        }
```
コメントによると IL2CPP 環境（ここでいう IL2CPP 環境とは本来の意味での IL2CPP 環境であり MOD の IL2CPP 環境とは異なる点に注意）において静的コンストラクタの動きに対する対応として RuntimeInitializeOnLoadMethod を使っている。

MOD として上記コードを取り込んだ場合、マネージドコードとして動くので静的コンストラクタも普通に動く。

従って、[RuntimeInitializeOnLoadMethod(loadType: RuntimeInitializeLoadType.SubsystemRegistration)] はコメントアウトして構わないと判断する。

### 属性クラス: RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)
関連するコードは以下の通り。
- InputSystem/InputSystem.cs
```C#:InputSystem/InputSystem.cs
        // [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
        private static void RunInitialUpdate()
        {
            // Request an initial Update so that user methods such as Start and Awake
            // can access the input devices.
            //
            // NOTE: We use InputUpdateType.None here to run a "null" update. InputManager.OnBeforeUpdate()
            //       and InputManager.OnUpdate() will both early out when comparing this to their update
            //       mask but will still restore devices. This means we're not actually processing input,
            //       but we will force the runtime to push its devices.
            Update(InputUpdateType.None);
```
これは無視できない。SceneManager.sceneLoaded で置き換える。

RuntimeInitializeLoadType.BeforeSceneLoad と SceneManager.sceneLoaded の実行タイミングは厳密には異なるが、
com.unity.inputsystem を使ったプログラムはマネージドコード側にしか存在しないため自分自身の作りで問題を排除できる。

----
## 5. 個別対応
### ISerializationCallbackReceiver 関連
Il2CppInterop によってインターフェイスから具象クラスに変わってしまっており、それによってコンパイルエラーが発生する。

シリアライズ関連の実装は不要と判断し、ISerializationCallbackReceiver の実装をコメントアウトする。

### JsonUtility 関連
JsonUtility(UnityEngine.JSONSerializeModule.dll) を使って JSON の読み書きを行っている箇所がいくつか存在するが、マネージドコードのインスタンスを渡して動くとは思えない。

Json.NET などマネージドコードで動くライブラリで置き換える必要がある。しかし、本当に必要なのかは検討が必要である（未検討、動かしてみて考える）。

いったん以下のダミー実装を追加してコンパイルエラーを回避する。

```
namespace UnityEngine.InputSystem
{
    internal class JsonUtility
    {
        public static T FromJson<T>(string json) => default(T);
        public static string ToJson(object obj) => "";
        public static string ToJson(object obj, bool prettyPrint) => "";
    }
}
```

### UnityEngine.InputSystem.LowLevel.InputEvent 関連
以下のフィールドを参照する箇所で多数のコンパイルエラーが出ている。
```
        [FieldOffset(0)]
        private NativeInputEvent m_Event;
```
Il2CppInterop によって UnityEngineInternal.Input.NativeInputEvent の詳細なフィールドの定義がなくなったのが原因のようである。

InputEvent 自体も struct であり、また、m_Event の利用は InputEvent 内で閉じてそう。

元々の NativeInputEvent の定義を再実装して置き換えてみる。

### Unity.Collections.NativeArray<T> 関連
Unity.Collections.NativeArray<T> が Il2CppInterop によって IDiposable を実装していないため using でコンパイルエラーが出る。

using を解除し try ～ finally で自前で Dispose を実行する形に書き換える。
