## 1. コンパイルシンボルの決定
以下の通りとした。

```
ENABLE_VR;ANIMATION_MODULE_PRESENT;INPUT_SYSTEM_1_1_OR_NEWER;PHYSICS2D_MODULE_PRESENT;UNITY_2020_1_OR_NEWER;UNITY_2021_1_OR_NEWER
```

## 2. ビルドエラーの除去
### 2.1. 属性クラス対応
|属性クラス|対応|補足|
|----|----|----|
|BeforeRenderOrder|コメントアウト|影響あるかもだが…|
|DefaultExecutionOrder|コメントアウト|影響あるかもだが…|
|RequireComponent|後述|動作に関連|
|RuntimeInitializeOnLoadMethod|コメントアウト|動作に関連、しかし該当メソッドが全て空だった|

#### 属性クラス: BeforeRenderOrder
XRInteractionManager と XRInteractionLineVisual の 2 つのクラスが関係する。
もしも必要ならなら RenderPipelineManager.beginContextRendering イベントを仲介するクラスを作って制御する。

#### 属性クラス: RequireComponent
Awake で gameObject.AddComponent をする。

### 2.2. コレクションの対応
List や Queue などのパッケージを System.Collections.Generic を Il2CppSystem.Collections.Generic に変更する。
関連してコンパイルエラーとなる箇所も必要に応じて解決する。

### 2.3. System.Type -> Il2CppSystem.Type 変換
```
変更前：
typeof(xxx)
変更後：
Il2CppInterop.Runtime.Il2CppType.From(typeof(xxx))
```

### 2.4. InputDevice.TryGetFeatureValue 関連
InputDevices.TryGetFeatureValue で代替を実装して置き換える。

### 2.5. ISerializationCallbackReceiver の対応
関連コードをコメントアウトする。

### 2.6. アクセス修飾子の調整
Il2CppInterop によって復元された UnityEngine 系クラスの可視性がオリジナルと変わっていることにより子クラスの再実装メソッドでアクセス修飾子エラーが発生するのでアクセス修飾子を調整する。

### 2.X. その他
#### RaycastResult の Nullable の解除
RaycastResult が struct から class に変わっており、Nullable なコードがビルドエラーになっている。以下の対応を行う。
- 型の ? を外す。
- .HasValue を != null に変更する。
- .Value を外す。

#### PhysicsSceneExtensions / PhysicsSceneExtensions2D に置き換え
```C#
変更前：
scene.GetPhysicsScene()
scene.GetPhysicsScene2D()
変更後：
UnityEngine.PhysicsSceneExtensions.GetPhysicsScene(scene)
UnityEngine.PhysicsSceneExtensions2D.GetPhysicsScene2D(scene)
```

#### Plane コンストラクタの置き換え
```C#
変更前：
var plane = new Plane(a, b, c);
変更後：
var plane = new Plane();
plane.Set3Points(a, b, c);
```

#### Pose コンストラクタの置き換え
```C#
// 変更前（コンパイルエラー）
new Pose(position, rotation);
// 変更後
new Pose{ position = position, rotation = rotation };
```

#### Physics.DefaultRaycastLayers の置き換え
```C#
// 変更前（コンパイルエラー）
Physics.DefaultRaycastLayers
// 変更後
-5
```

#### Resources.Load 関連
型を明示する。

#### Debug.LogWarningFormat を調整
$"" で調整した。
