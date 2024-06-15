## 1. コンパイルシンボルの決定
「#if」キーワードで全体を概観した上で条件付きコンパイルシンボルを以下の通りとした。

```
INCLUDE_PHYSICS_MODULE;INCLUDE_UGUI;INCLUDE_INPUT_SYSTEM;NET_4_6
```

## 2. ビルドエラー対応
### 2.1. 属性クラスの対応
|属性クラス|対応|補足|
|----|----|----|
|AddComponentMenu|コメントアウト|UnityEditor 系|
|DisallowMultipleComponent|コメントアウト|表明系|
|ExecuteInEditMode|コメントアウト|UnityEditor 系|
|FormerlySerializedAs|コメントアウト|シリアライズ系|
|HideInInspector|コメントアウト|UnityEditor 系|
|HelpURL|コメントアウト|UnityEditor 系|
|SerializeField|コメントアウト|シリアライズ系|
|Tooltip|コメントアウト|UnityEditor 系|

### 2.2. コレクションの対応
List や Queue などのパッケージを System.Collections.Generic を Il2CppSystem.Collections.Generic に変更する。
関連してコンパイルエラーとなる箇所も必要に応じて解決する。例えば以下のような変更も含む。
```C#
変更前：
k_TempComponentList.AddRange(componentList);
変更後：
foreach (var i in componentList) k_TempComponentList.Add(i);
```

### 2.X. 個別対応
#### StartCoroutine 関連
BepInEx.Unity.IL2CPP.Utils.MonoBehaviourExtensions を適用する。

具体的な対応は以下の通り。
- using BepInEx.Unity.IL2CPP.Utils; を追加する。
- StartCoroutine を this.StartCoroutine に変更し、MonoBehaviourExtensions.StartCoroutine を適用する。

#### Debug.LogException 関連
Debug.LogException の引数が System.Exception から Il2CppSystem.Exception に変わっているので、それによってコンパイルエラーを解決する。

#### Resources.Load 関連
型を明示する。

----

### その他
#### Pose 生成
```C#
// 変更前（コンパイルエラー）
new Pose(position, rotation);
// 変更後
new Pose{ position = position, rotation = rotation };
```
