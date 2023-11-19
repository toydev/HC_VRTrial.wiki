# VR Trial mod for Honey Come 開発者向けホーム
## 目的
本プロジェクトは以下を目的としています。

- VR 化の基礎知識の共有
  - VR 化の可能性を一人でも感じることができたら成功です。
  - VR 化のプログラムが自分でも作れると一人でも感じることができたらより良いです。
- VR 化の課題の共有と解決のための試行錯誤の実験場の提供
  - VR 化の課題に取り組む人が一人でも増えたら成功です。
  - VR 化の課題を克服出来たらより良いです。
- VR 化 Mod のベースの提供
  - これを元に本格的な VR 化 mod が生まれたら成功です。
  - 各自の好みの VR 化 mod がいくつか生まれたらなお良いです。
  - 人類総 VR 化プログラミングの時代が到来したら大成功です。

このプロジェクトは**実用を目指しません**。シンプル・コンパクトであることを重視します。

----

## Git ブランチ運用
IL2CPP 対応手続きを整理し、理解できる状態を維持するために特殊なブランチ運用を行います。

ブランチは単純成長しません。複数のコミットをまとめたり、順番を入れ替えたりなど再整理することがあります。

----

## 開発の始め方
### 必要なもの
- Visual Studio Community 2022
  - 個別のコンポーネント
    - .NET 6.0 ランタイム
- Honey Come

### 準備
- 環境変数を定義します。

BepInEx 関連の DLL 参照に使用します。

|名前|内容|例|
|----|----|----|
|HC_VRTrial_GAME_HOME|Honey Come のインストールディレクトリ|C:\ILLGAMES\HoneyCome|

- HC_VRTrial/HC_VRTrial.sln を開き、構成「Debug」「Any CPU」でビルドします。
- HC_VRTrial/Scripts/setup_debug_env.bat を実行します。

HC_VRTrial_GAME_HOME 配下に必要なファイルのコピーと DLL のシンボリックリンクの作成を行います。
１度実行すれば BepInEx は最新ビルドの DLL を使用します。

clean_debug_env.bat で解除できます。

----

## ソースの読み方
HC_VRTrial/HC_VRTrial/Plugin.cs が BepInEx Plugin のエントリーポイントなのでそこから読み進めるのがお勧めです。

HC_VRTrial/HC_VRTrial プロジェクト配下が VR mod の本体です。VR mod の作り方の基本を知りたい方はここを読む形になります。

HC_VRTrial/SteamVRLib_XXX プロジェクト群は SteamVR Plugin を使うためのソース群です。Unity プロジェクトの組み込みのものに対して IL2CPP 対応を行ったものになります。基本的にはブラックボックス扱いで良いですが、課題を解決するにあたって触れる必要が出てくることがあります。
