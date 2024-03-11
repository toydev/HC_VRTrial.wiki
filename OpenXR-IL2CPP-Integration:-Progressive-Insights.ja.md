## 概要
ここは OpenXR の IL2CPP 対応を試行錯誤する過程で得た情報を整理していく場所です。

## 前提
- [Unity 2021.3.14f1](https://unity.com/ja/releases/editor/whats-new/2021.3.14)

## 取り込みパッケージ
- com.unity.inputsystem@1.4.4
  - InputSystem 配下の *.cs（サブディレクトリ含む、InputSystem/Editor は除く）
- com.unity.xr.management@4.2.0
  - Runtime 配下の *.cs
- com.unity.xr.openxr@1.5.3
  - Runtime 配下の *.cs
  - Runtime/UnitySubsystemsManifest.json
  - Runtime/windows/x64/UnityOpenXR.dll
  - RuntimeLoaders/windows/x64/openxr_loader.dll

## com.unity.inputsystem
キーボード、マウス、ゲームパッド、タッチ、VRなど、さまざまな入力デバイスからのイベントを扱うための拡張性とカスタマイズ性を持った入力システムである。
HMD や VR コントローラーのトラッキングの前提となっているっぽい（未確認）。

