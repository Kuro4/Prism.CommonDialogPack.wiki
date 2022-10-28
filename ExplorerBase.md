ファイル、フォルダを表示するエクスプローラーです。<br/>
[FileSelect Dialog](FileSelectDialog), [FolderSelect Dialog](FolderSelectDialog), [FileSave Dialog](FileSaveDialog) で使用されています。<br/>

## ディレクトリ記憶機能
ExplorerBase はディレクトリ記憶機能を持っており、最後に表示したディレクトリパスを保存し、次回起動時にそのディレクトリを CurrentDirectory として初期表示します。<br/>
この機能はデフォルトで有効になっており、`Prism.CommonDialogPack.DialogSettings` の `EnableDirectoryMemoization()` と `DisableDirectoryMemoization()` で有効無効を設定することができます。<br/>
また、 `SetCurrentDirectoryPath(string path)` を使用すると任意のディレクトリを CurrentDirectory に設定することができます。<br/>

## DialogParameters

ここでは `ExplorerBase` を使用した Dialog で指定できる `DialogParameters` について解説します。<br/>

### [ExplorerIcons](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerIcons.cs)
このクラスの各プロパティに `System.Windows.Media.ImageSource` 型でアイコンを指定することでエクスプローラー内の各アイコンを変更することができます。

![ExplorerDialog001](https://user-images.githubusercontent.com/23732970/198450679-26aa8388-4f1f-4610-9770-09beced0eb94.png)

|No.|名前|内容|
|:---:|:---:|:---:|
|①|BackWardIcon|戻るボタンのアイコン|
|②|ForwardIcon|進むボタンのアイコン|
|③|UpIcon|上の階層に移動するボタンのアイコン|
|④|ReloadIcon|リロードボタンのアイコン|
|⑤|FolderClosedIcon|フォルダ未展開時のアイコン|
|⑥|FolderOpenedIcon|フォルダ展開時のアイコン|
|⑦|FileIcon|ファイルのアイコン|

### [TextResource](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerBaseTextResource.cs)
エクスプローラーで表示している情報のカラム名を変更することができます。

![ExplorerDialog002](https://user-images.githubusercontent.com/23732970/198455642-2c2fc66f-7c7a-449d-ac4e-c697ebe621ae.png)

|No.|名前|内容|
|:---:|:---:|:---:|
|①|FileName|名前|
|②|FileDateModified|更新日時|
|③|FileType|種類|
|④|FileSize|サイズ|