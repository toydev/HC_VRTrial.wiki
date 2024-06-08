## サブシステム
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
