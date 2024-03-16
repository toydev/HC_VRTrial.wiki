## 概要
ここは OpenXR の IL2CPP 対応を試行錯誤する過程で得た情報を整理していく場所です。

## 前提
- [Unity 2021.3.14f1](https://unity.com/ja/releases/editor/whats-new/2021.3.14)

## 取り込みパッケージ
- 「を整理していく場所です。

## 前提
- [Unity 2021.3.14f1](https://unity.com/ja/releases/editor/whats-new/2021.3.14)

## 取り込みパッケージ
- com.unity.inputsystem@1.4.4（メインで試行錯誤中）
  - InputSystem 配下の *.cs（サブディレクトリ含む、InputSystem/Editor は除く）
- com.unity.xr.management@4.2.0（SteamVR 対応時に対応済みなのでそのまま使えると推測）
  - Runtime 配下の *.cs
- [com.unity.xr.openxr@1.5.3](/OpenXR-IL2CPP-Integration-com.unity.xr.openxr.ja)
  - Runtime 配下の *.cs
  - Runtime/UnitySubsystemsManifest.json
  - Runtime/windows/x64/UnityOpenXR.dll
  - RuntimeLoaders/windows/x64/openxr_loader.dll

## com.unity.inputsystem
### 概要
キーボード、マウス、ゲームパッド、タッチ、VRなど、さまざまな入力デバイスからのイベントを扱うための拡張性とカスタマイズ性を持った入力システムである。
HMD や VR コントローラーのトラッキングの前提となっているっぽい（未確認）。

### InputControl 属性クラス
PropertyAttribute の派生（大元は Il2CppSystem.Attribute）になってしまい属性クラスとして機能しなくなってしまっている。
PropertyAttribute の派生を止め、System.Attribute を派生させて再実装できる可能性がある。

com.unity.xr.openxr に使っている箇所が多数存在する（確認済み）。

以下の参照個所を調査し、再実装の必要性について調査する（未調査）。

- InputBindingComposite.GetExpectedControlLayoutName
- InputBindingComposite.GetPartNames
- InputControlLayout.AddControlItemsFromMembers

(上記、調査中）UnityEngine.InputSystem.XR.XRLayoutBuilder から使っているかも…？

再実装が必要な場合、上記の参照箇所が機能するように再実装する。
再実装が不要な場合、全ての InputControl 属性クラスの付与箇所をコメントアウトする。

### [RuntimeInitializeOnLoadMethod(loadType: RuntimeInitializeLoadType.SubsystemRegistration)] 属性クラス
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

従って、[RuntimeInitializeOnLoadMethod(loadType: RuntimeInitializeLoadType.SubsystemRegistration)] はコメントアウトして構わない。

### [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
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

### InputSystem/Plugins 配下
プリプロセッサにより Plugins 配下のビルドを制御している。
OpenXR 対応に必要な最小限の条件付きコンパイルシンボルを検討する必要がある（未検討）。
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

これは UnityEditor で入力を MonoBehaviour のメソッドにバインドして使うといった類の高レベルの機能と思われるので必須ではない（現段階では実装を削除する予定）。

どうしても必要な場合は C# のデリゲートやイベントによる低レベル実装で置き換える。これを使って定義する必要のある追加のイベントがあるとしたらそれはマネージドコード上で動くものであるためこの対応で十分であると想像する。

### JsonUtility
JsonUtility(UnityEngine.JSONSerializeModule.dll) を使って JSON の読み書きを行っている箇所がいくつか存在するが、マネージドコードのインスタンスを渡して動くとは思えない。

Json.NET などマネージドコードで動くライブラリで置き換える必要がある。

しかし、本当に必要なのかは検討が必要である（未検討）。不要ならそれらのコードを無効化するだけで良い。

## com.unity.xr.openxr
### サブシステム
以下のファイルをゲームに配置する実験を行った。
- Runtime/UnitySubsystemsManifest.json
- Runtime/windows/x64/UnityOpenXR.dll
- RuntimeLoaders/windows/x64/openxr_loader.dll

サブシステムとして認識することを確認できた。
```
[Subsystems] Discovering subsystems at path C:/ILLGAMES/HoneyCome/HoneyCome_Data/UnitySubsystems
[Subsystems] No descriptors matched for  examples in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json.
[Subsystems] 1 'inputs' descriptors matched in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json
[Subsystems] 1 'displays' descriptors matched in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json
[Subsystems] No descriptors matched for  meshings in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json.
```
