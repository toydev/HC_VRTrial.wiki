## 1. サブシステム認識実験
以下のファイルをゲームに配置する実験を行いました。
- `Runtime/UnitySubsystemsManifest.json`
- `Runtime/windows/x64/UnityOpenXR.dll`
- `RuntimeLoaders/windows/x64/openxr_loader.dll`

サブシステムとして認識することを確認できました。
```
[Subsystems] Discovering subsystems at path C:/ILLGAMES/HoneyCome/HoneyCome_Data/UnitySubsystems
[Subsystems] No descriptors matched for  examples in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json.
[Subsystems] 1 'inputs' descriptors matched in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json
[Subsystems] 1 'displays' descriptors matched in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json
[Subsystems] No descriptors matched for  meshings in UnitySubsystems/UnityOpenXR/UnitySubsystemsManifest.json.
```

## 2. コンパイルシンボルの決定
以下の通りとしました。

```
UNITY_2019_3_OR_NEWER;UNITY_2021_3_OR_NEWER
```

## 3. ビルドエラーの除去
### EyeTrackingUsages のコメントアウト
`InputFeatureUsage` のジェネリクスに関するコンパイルエラーの対応として `EyeTrackingUsages` 全体をコメントアウトします。

視線インタラクションに関連するものらしく無くても直ちに問題にならないと判断しました。
