# 概要
BepInEx on IL2CPP に OpenXR を組み込んでゲームの VR 化を行う試みについてまとめています。

必要な関連ソースな Unity Editor で OpenXR プロジェクトを作成して手に入れます。本来それらのソースは Unity Editor がビルドしますが、BepInEx プラグインに統合するには自前でビルドする必要があります。
Unity Editor によるビルドは IL2CPP によって C++ コードを経てゲームバイナリに統合されます。

一方で BepInEx プラグインで関連ソースをビルドするにはマネージドコードのままビルドして BepInEx プラグインに統合します。
BepInEx on IL2CPP の場合、マネージコードから Unity 機能へのアクセスは Il2CppInterop を介す必要があり、そのままのソースではビルドできず適合作業が必要となります。

この wiki はその適合作業を整理しています。

# 前提
- [Unity 2021.3.14f1](https://unity.com/ja/releases/editor/whats-new/2021.3.14)
- [OpenXR Plugin 1.5.3])(https://docs.unity3d.com/Packages/com.unity.xr.openxr@1.5/manual/index.html)

# 取り込みパッケージ
- [com.unity.inputsystem@1.4.4](OpenXR-IL2CPP-Integration-com.unity.inputsystem.ja)
  - 依存
    - com.unity.xr.core-utils が前提としている。
    - com.unity.xr.openxr が前提としている。
    - com.unity.xr.interaction.toolkit が前提としている。
  - 取込対象
    - Unity プロジェクトルート/Library/PackageCache/com.unity.inputsystem@1.4.4/InputSystem 配下の *.cs（サブディレクトリ含む、Editor, Plugins/PlayerInput, Devices/Remote は除く）
- [com.unity.xr.management@4.2.0](OpenXR-IL2CPP-Integration-com.unity.xr.management)
  - 依存
    - com.unity.xr.openxr が前提としている。
  - 取込対象
    - Unity プロジェクトルート/Library/PackageCache/com.unity.xr.management@4.2.0/Runtime 配下の *.cs
- [com.unity.xr.core-utils@2.0.0](OpenXR-IL2CPP-Integration-com.unity.xr.core-utils.ja)
  - 依存
    - com.unity.xr.interaction.toolkit が前提としている。
  - 取込対象
    - Unity プロジェクトルート/Library/PackageCache/com.unity.xr.core-utils@2.0.0/Runtime 配下の *.cs（サブディレクトリ含む）
- [com.unity.xr.openxr@1.5.3](OpenXR-IL2CPP-Integration-com.unity.xr.openxr.ja)
  - 取込対象
    - Unity プロジェクトルート/Library/PackageCache/com.unity.xr.openxr@1.5.3/Runtime 配下
      - *.cs
      - UnitySubsystemsManifest.json
      - windows/x64/UnityOpenXR.dll
      - Loaders/windows/x64/openxr_loader.dll
- [com.unity.xr.interaction.toolkit@2.0.4](OpenXR-IL2CPP-Integration-com.unity.xr.interaction.toolkit.ja)
  - 取込対象
    - Unity プロジェクトルート/Library/PackageCache/com.unity.xr.interaction.toolkit@2.0.4/Runtime 配下の *.cs（サブディレクトリ含む、AR は除く）
