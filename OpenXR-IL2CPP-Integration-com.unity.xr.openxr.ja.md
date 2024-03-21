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
|FormerlySerializedAs|コメントアウト|シリアライズ系|
|HideInInspector|コメントアウト|UnityEditor 系|
|SerializeField|コメントアウト|シリアライズ系|
