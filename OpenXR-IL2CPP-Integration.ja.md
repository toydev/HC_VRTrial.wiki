## 概要
ここは OpenXR の IL2CPP 対応を試行錯誤する過程で得た情報を整理していく場所です。

全体的にコンパイルエラー除去済みです。ランタイムエラーに対処中です。
画面が見えるところまでは行っていませんが HMD からの反応を感じるところまで行っています。

## 前提
- [Unity 2021.3.14f1](https://unity.com/ja/releases/editor/whats-new/2021.3.14)

## 取り込みパッケージ
- [com.unity.inputsystem@1.4.4](OpenXR-IL2CPP-Integration-com.unity.inputsystem.ja)
  - InputSystem 配下の *.cs（サブディレクトリ含む、Editor, Plugins/PlayerInput, Devices/Remote は除く）
- com.unity.xr.management@4.2.0（SteamVR 対応時に対応済みなのでそのまま使えると推測）
  - Runtime 配下の *.cs
- [com.unity.xr.openxr@1.5.3](OpenXR-IL2CPP-Integration-com.unity.xr.openxr.ja)
  - Runtime 配下の *.cs
  - Runtime/UnitySubsystemsManifest.json
  - Runtime/windows/x64/UnityOpenXR.dll
  - RuntimeLoaders/windows/x64/openxr_loader.dll
