オリジナル
- https://github.com/Caeden117/ChroMapper/blob/master/PLUGINS.md

# プラグイン作成ガイド

ChroMapper には基本的なプラグインローダーが含まれており、ディレクトリのルートにある `Plugins` フォルダからプラグインをロードすることができます。

プラグインは、エディターの機能追加、プログラムのカスタマイズ、[ルック＆フィール](https://e-words.jp/w/%E3%83%AB%E3%83%83%E3%82%AF%E3%82%A2%E3%83%B3%E3%83%89%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB.html)の編集、あるいはChroMapperの別のフォークにすることが適切ではないようなコードを開発するために使用することができます。

## プラグインプロジェクトのセットアップ方法
* Visual Studioで、.NET Frameworkを対象としたクラスライブラリを新規に作成します。.NET Standardと.NET Coreは未検証ですので、ご自身の責任でご利用ください。
* ChroMapper のコアファイルである `Main.dll` への参照を追加します。これは、`ChroMapper_Data/Managed`フォルダに格納されています。
* その他、必要な ChroMapper や Unity のライブラリへの参照を追加します。これらは `ChroMapper_Data/Managed` フォルダにあります:
    * `UnityEngine.CoreModule.dll` - Unityのコアとなる部分です。Unityエンジンにアクセスする必要がある場合に参照します。
    * `UnityEngine.UI.dll` - UnityのUIシステムです。カスタムUIを作成する場合はこちらを参考にしてください。
    * `Unity.TextMeshPro.dll` - ChroMapperが使用するテキストシステムです。
    * `Unity.InputSystem.dll` - ChroMapperで多用される新入力システム。
    * `UnityEngine.InputLegacyModule.dll` - もう少しシンプルに使える「旧入力システム」。
    * `FileBrowser.dll` - ChroMapperが使用するクロスプラットフォームのFile Browserシステム。
    * `Intersections.dll` - ChroMapper's 製作、高速レイキャスティングシステム。
    * `Plugins.dll` - ChroMapper の JSON ライブラリが含まれています。
* ChroMapper が読み込む、以下の例のようなクラスを作成します。
* プロジェクトをビルドし、ビルドした `.dll` ファイルを `Plugins` フォルダに配置します。

```csharp
[Plugin("Plugin Name")]
public class Plugin
{
    [Init]
    private void Init()
    {
        Debug.Log("Plugin has loaded!");
    }
		
    [Exit]
    private void Exit()
    {
        Debug.Log("Application has closed!");
    }
}
```

今のところプラグインのインターフェースは非常に素っ気ないものですが、将来的には拡張されるかもしれません。

## CMUI
CMUI は、ChroMapper `0.8.459` で導入された、UI を作成するためのプラグインにフレンドリーなインターフェイスです。これは古いダイアログボックス APIに後付けされており、近い将来、展開が拡大される予定です。

### カスタムダイアログ ボックスの作成
ほとんどの開発者にとって、CMUIはダイアログボックスから始まります。ダイアログボックスシステムは、内部で CMUI を使用するように完全に刷新されました。既存のダイアログボックスAPIは引き続き機能しますが、何か高度なものに使用する場合は、新しいダイアログボックスAPIを使用して、全てを1つのボックスにまとめることをお勧めします。

CMUIを利用した新しいダイアログボックスを作成するには、`PersistentUI.Instance.CreateDialogBox()`を呼び出します。そうすると、新しく作成された`DialogBox`オブジェクトが返され、これはダイアログボックス自体の管理に使用されます。

### コンポーネントの追加
CMUIは**コンポーネント**で動作します。CMUIのコンテキストでは、コンポーネントは事前に作成されたUIをラップし、そのUI用の使いやすいAPIを公開します。各CMUIコンポーネントは、特定の型（`int`や`string`などのプリミティブ型から、`Colors`や`Progress<float>`などの大きな構造体やクラスまで）を扱うように設計されているか、全く型を扱わずに存在することができます。また、ほとんどのコンポーネントにはラベルが含まれており、オンとオフを切り替えることができます。

コンポーネントを追加するには、`dialogBox.AddComponent`を呼び出します。このメソッドには、2つのオーバーロードがあります。1つはジェネリックタイプで、もう1つはジェネリックタイプではありません。ほとんどの場合、ジェネリックタイプバージョンを使用することをお勧めします。いずれにせよ、追加したいCMUIコンポーネントタイプを定義する必要があります。

CMUIコンポーネントには、以下のものが含まれます（ただし、これらに限定されるものではありません）。
- `TextComponent` : シンプルな静的ラベル
- `TextBoxComponent` : テキストボックス
- `ToggleComponent` : シンプルなON/OFFトグル
- `SliderComponent` : 最小値、最大値、および精度を設定可能なスライダー
- `ButtonComponent` : クリック時にアクション実行
- `DropdownComponent` : アイテムのリストを選択

各CMUIコンポーネントには、使用可能な拡張メソッドがいくつかあります。また、連鎖的に使用できるメソッドも個別に用意されていますので、使用可能なメソッドを確認してください。

ほとんどの場合、`component.WithInitialValue()` と `component.OnChanged` を使って、開始値と、その値が変更されたときの動作を定義することになると思います。

### フッターボタン
ダイアログボックスを操作する場合、ボックスのフッターにいくつかのボタンを定義して、ユーザーの選択内容を送信するか、単にダイアログボックスを完全に閉じる必要がある場合があります。

フッターボタンを追加するには、単に`dialogBox.AddFooterButton`を使用します。これらをクリックすると、常にダイアログボックスが閉じます。提供された `onClick` パラメータも、ダイアログ ボックスが閉じる前に実行されます。

### ダイアログボックスの表示
以前のダイアログボックスAPIとは異なり、カスタムダイアログボックスを扱うときは、明示的にユーザーに対してボックスを開くことが求められます。これは主に、最初にダイアログボックスを作成し、後でそれをユーザに見せるためです。

ダイアログボックスを開くには、`dialogBox.Open()` を呼び出すだけです。ダイアログボックスを閉じるには、`dialogBox.Close()` を呼び出します。

**重要!** デフォルトでは、カスタムダイアログボックスは閉じると **常に** 自己破壊します。この動作を防ぐには、`dialogBox.DontDestroyOnClose()` を呼び出します。ただし、これを行う場合は、ダイアログボックスの有効期間を管理する責任があります。

### ダイアログボックス以外のCMUI
CMUIの主な使用例は高度なダイアログボックスを作成することですが、CMUI自体はどこでも使用できるほどシンプルです。

CMUIコンポーネントをアタッチしたい外部UI がある場合でも、`ComponentStoreSO.Instance.InstantiateCMUIComponentForComponentType` を使用してコンポーネントを追加できます。これらのコンポーネントの有効期間の管理はあなたの責任となるため、適切にキャッシュおよび破棄してください。

どの CMUI コンポーネントが必要かは特に気にせず、タイプを処理できる CMUI コンポーネントだけが必要な場合は、`ComponentStoreSO.Instance.InstantiateCMUIComponentForHandledType` を使用することもできます。

## ExtensionButtons（拡張ボタン）
エディタの右側ポップアウトパネルに表示する、独自のボタンを登録することができます。これは、プラグインの `Init` 関数か、エディタシーンが始まる前に行う必要があります。

ボタンを登録するには、次のように呼び出します。
```csharp
ExtensionButton button = ExtensionButtons.AddButton(iconSprite, "This is the tooltip", OnButtonClick);
```
AddButton は `ExtensionButton` を返します。これは、登録した後にボタンのプロパティを変更したい場合に使用します。

## Requirement Checks
ChroMapper `0.7.386`で、譜面の`_requirements`と`_suggestions`を設定するための新しいモジュールシステムが追加されました。この新しいシステムにより、外部プラグインは、譜面が特定のMODや機能を提案したり、要求したりするための独自のRequirementチェックを登録することができるようになりました。

※要するに、譜面の`info.dat`の`_difficultyBeatmaps : [{"_customData" : {"_requirements" : []},{"_suggestions" : []}}]`を設定するための機能

現在、ChroMapperには、以下のMODのための6つの要件チェックが組み込まれています:
- Chroma 2.0
- Chroma 1.0
- Noodle Extensions
- Mapping Extensions
- Cinema
- Sound Extensions

### Custom Requirement Checks
独自のRequirementチェックを作成するには、ChroMapperの抽象クラスである`RequirementCheck`を継承したC#のクラスファイルを新規に作成し、必要なものを実装してください。

```csharp
public class MyCustomModCheck : RequirementCheck
{
    public override string Name => "Mod or Feature Name";

    public override RequirementType IsRequiredOrSuggested(BeatSaberSong.DifficultyBeatmap mapInfo, BeatSaberMap map)
    {
        return RequirementType.None;
    }
}
```
ChroMapper にRequirementチェックを登録するには、静的メソッド `RequirementCheck.RegisterRequirement` を呼び出し、そのインスタンスを独自のRequirementチェックに渡します。

```csharp
[Plugin("My Plugin")]
public class MyPlugin
{
    [Init]
    private void Init()
    {
        RequirementCheck.RegisterRequirement(new MyCustomModCheck());
    }
}
```

#### `Name`
この `Name` プロパティは、譜面の`info.dat`の`_requirements` または `_suggestions` 配列の内部に格納されるものです。ChroMapper で検出する必要のある Mod の名前と一致することを確認してください。

#### `IsRequiredOrSuggested`(必須または推奨)
このメソッドは、マップと難易度情報を処理し、要件や提案を追加すべきかどうかを判断する。これは3つの値を持つ列挙型である`RequirementType`を返します:
- `RequirementType.Requirement`: これが返された場合、ChroMapperはNameプロパティをその難易度の必須の要件として追加します。
- `RequirementType.Suggestion`: これが返された場合、ChroMapperは、難易度の推奨の提案として、Nameプロパティを追加します。
- `RequirementType.None`: これが返された場合、ChroMapperは何も行いません。これは、ほとんどの場合、デフォルト値として設定する必要があります。

## 法的事項

あるユーザはこう思うかもしれません: GPLv2についてはどうでしょうか? これらのプラグインはGPLv2で配布、リリースされることを余儀なくされるのではないでしょうか?

GPLv2ライセンスを注意深く検討した結果、これらのプラグインはこの条項に該当すると判断しました。:

```
もしその作品の特定できる部分が『プログラム』から派生したものではなく、それ自体が独立した別個の作品であると合理的に考えられるならば、あなたがそれらを別個の作品として頒布するとき、この契約書とその条件はそれらの部分には適用されない。
```

原則として: GPLv2 の悪名高い「感染」効果は、ChroMapper 用に作成したプラグインには適用されません。

もう少し詳しく言うと: 私はChroMapperのプラグインを派生したものとは考えず、独立した別の作品と考えます。そのため、GPLv2には、ソースコードと改変を同一のライセンスで利用可能にすることについて述べている第2条と第3条が適用されません。