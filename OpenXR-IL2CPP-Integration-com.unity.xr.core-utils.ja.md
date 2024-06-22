## 1. コンパイルシンボルの決定
以下の通りとした。

```
INCLUDE_PHYSICS_MODULE;INCLUDE_UGUI;INCLUDE_INPUT_SYSTEM;NET_4_6
```

## 2. ビルドエラーの除去
### 2.1. 属性クラス対応
コメントアウトのみ。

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
