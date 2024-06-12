## 1. サブシステム認識実験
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

## 2. コンパイルシンボルの決定
「#if」キーワードで全体を概観した上で条件付きコンパイルシンボルを以下の通りとした。

```
UNITY_2019_3_OR_NEWER;UNITY_2021_3_OR_NEWER
```

## 3. ビルドエラー対応
### 3.1. 属性クラスの対応
|属性クラス|対応|補足|
|----|----|----|
|AOT.MonoPInvokeCallback|コメントアウト（詳細後述）|ビルド系|
|FormerlySerializedAs|コメントアウト|シリアライズ系|
|Preserve|コメントアウト|ビルド系|
|HideInInspector|コメントアウト|UnityEditor 系|
|SerializeField|コメントアウト|シリアライズ系|

#### AOT.MonoPInvokeCallback(typeof(ReceiveNativeEventDelegate))
IL2CPP ビルドにおいてネイティブコードからコールバックを受信するメソッドに付与する属性クラスである。

MOD のコードは IL2CPP ビルドの対象ではなくマネージドコードのまま動くためこの属性クラスは不要である。

### 3.2. サブシステム関連
#### ジェネリクス方式から文字列 ID 方式にサブシステムの識別方式を変更
IL2CPP でジェネリクスを扱うのは難しいので XRDisplaySubsystem / XRInputSubsystem を全般的にIntegratedSubsystem として扱い、識別が必要な場合は追加した以下の定数を使って識別する形で全体的に書き換える。

```
    public partial class OpenXRLoaderBase : XRLoaderHelper
    {
        public const string OPEN_XR_DISPLAY = "OpenXR Display";
        public const string OPEN_XR_INPUT = "OpenXR Input";
```

また、IntegratedSubsystem には IL2CPP の stripping により消失し、かつ Il2CppInterop による復元がうまくいっていないメソッドがいくつか存在するので手動で代替を実装し置き換えるなどして補う。

----

### 3.3. イベント関連
### Application.onBeforeRender
RenderPipelineManager.beginContextRendering に置き換える。

----

### 3.4. 個別対応
#### StartCoroutine 関連
BepInEx.Unity.IL2CPP.Utils.MonoBehaviourExtensions を適用する。

具体的な対応は以下の通り。
- using BepInEx.Unity.IL2CPP.Utils; を追加する。
- StartCoroutine を this.StartCoroutine に変更し、MonoBehaviourExtensions.StartCoroutine を適用する。

#### Debug.LogException 関連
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

#### EyeTrackingUsages のコメントアウト
InputFeatureUsage のジェネリクスに関するコンパイルエラーの対応として EyeTrackingUsages 全体をコメントアウトする。

視線インタラクションに関連するものらしく無くても直ちに問題にならないと判断した。

----

## 4. 実行時エラー対応
### 4.1. ClassInjector の適用
MonoBehaviour / ScriptableObject のクラスに以下の静的コンストラクタを追加する。
```
static Xxx()
{
    Il2CppInterop.Runtime.Injection.ClassInjector.RegisterTypeInIl2Cpp<Xxx>();
}
```
対象は以下の通り。
- UnityEngine.XR.OpenXR.Features.OpenXRFeature
- UnityEngine.XR.OpenXR.OpenXRLoader
- UnityEngine.XR.OpenXR.OpenXRRestarter
- UnityEngine.XR.OpenXR.OpenXRSettings

### 4.2. HideFromIl2Cpp 属性クラスの適用
ClassInjector を適用したクラスの IL2CPP 相互運用不可メソッド／プロパティに [Il2CppInterop.Runtime.Attributes.HideFromIl2Cpp] 属性クラスを適用する。

この作業をしないと ClassInjector 実行時にエラーが出るので、その実行時エラーをつぶす作業である。具体的にはメソッドの戻り値や引数の型／プロパティの型に純マネージドコードの型が含まれているもの全てに適用する。
