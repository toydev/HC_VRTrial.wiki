## コンパイルシンボルの決定
「#if」キーワードで全体を概観した上で条件付きコンパイルシンボルを以下の通りとした。

```
UNITY_2019_3_OR_NEWER;UNITY_2021_3_OR_NEWER
```

## 属性クラスの対応
|属性クラス|対応|補足|
|----|----|----|
|AOT.MonoPInvokeCallback|要検討|ネイティブコードとのブリッジ|
|FormerlySerializedAs|コメントアウト|シリアライズ系|
|Preserve|コメントアウト|ビルド系|
|HideInInspector|コメントアウト|UnityEditor 系|
|SerializeField|コメントアウト|シリアライズ系|

### AOT.MonoPInvokeCallback(typeof(ReceiveNativeEventDelegate))
XR デバイスからのイベントをネイティブコードから受け取るための定義と思われる。属性クラスは機能しないので代替方法を考える必要がある。
OpenXR の IL2CPP 対応の中で Il2CppInterop へのフィードバック以上にヘビーな個所である可能性が高い。

この属性クラスは Unity 本体によって読み取られ、UnityOpenXR.dll の橋渡しを経て openxr_loader.dll の低レベル API の結果をイベントとして受け取れるようにするためのものと推測する。

Unity 本体もしくは UnityOpenXR.dll のネイティブコードコールバック登録用の低レベル API は非公開の可能性が高く、それらによる代替は困難と想像する。
一方で openxr_loader.dll の低レベル API は公開されている可能性があり、それを直接利用し UnityOpenXR.dll が橋渡しとしてやっているであろうイベントへの変換を自前で実装する覚悟が必要である。
Update などで openxr_loader.dll の低レベル API を通じて XR デバイスの状態をポーリングするような実装になるのではないかと想像する。

まだ、想像しているだけ。

## サブシステム
### 実験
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

### ジェネリクス方式から文字列 ID 方式にサブシステムの識別方式を変更
IL2CPP でジェネリクスを扱うのは難しいので XRDisplaySubsystem / XRInputSubsystem を全般的にIntegratedSubsystem として扱い、識別が必要な場合は追加した以下の定数を使って識別する形で全体的に書き換える。

```
    public partial class OpenXRLoaderBase : XRLoaderHelper
    {
        public const string OPEN_XR_DISPLAY = "OpenXR Display";
        public const string OPEN_XR_INPUT = "OpenXR Input";
```

また、IntegratedSubsystem には IL2CPP の stripping により消失し、かつ Il2CppInterop による復元がうまくいっていないメソッドがいくつか存在するので手動で代替を実装し置き換えるなどして補う。

----

## イベント関連
### Application.onBeforeRender
RenderPipelineManager.beginContextRendering に置き換える。

----

## 個別対応
### StartCoroutine 関連
BepInEx.Unity.IL2CPP.Utils.MonoBehaviourExtensions を適用する。

具体的な対応は以下の通り。
- using BepInEx.Unity.IL2CPP.Utils; を追加する。
- StartCoroutine を this.StartCoroutine に変更し、MonoBehaviourExtensions.StartCoroutine を適用する。

### Debug.LogException 関連
Debug.LogException の引数が System.Exception から Il2CppSystem.Exception に変わっているので、それによってコンパイルエラーが発生する。

以下の実装を追加して置き換える。

```
namespace UnityEngine;

public class DebugEx
{
    public static void LogException(System.Exception e)
    {
        Debug.LogError(e.Message);
        Debug.LogError(e.StackTrace);
    }
}
```

### EyeTrackingUsages のコメントアウト
InputFeatureUsage のジェネリクスに関するコンパイルエラーの対応として EyeTrackingUsages 全体をコメントアウトする。

視線インタラクションに関連するものらしく無くても直ちに問題にならないと判断した。
