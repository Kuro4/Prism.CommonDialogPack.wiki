ファイル保存 Dialog です。

![FileSaveDialog001](https://user-images.githubusercontent.com/23732970/198500655-c277db30-4e03-43d8-9534-9cecc19b96e6.png)

## DialogParameters

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|FileNamePrefixText|string|ファイル名の前に表示されるテキスト|
|②|FileTypePrefixText|string|ファイルフィルターの前に表示されるテキスト|
|③|Filters|IEnumerable&lt;[Prism.CommonDialogPack.FileFilter](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/FileFilter.cs)&gt;|表示するファイルのフィルター|
|④|SaveButtonText|string|保存ボタンのテキスト|
|⑤|CancelButtonText|string|Cancel ボタンのテキスト|
|⑥|RootFolders|IEnumerable&lt;string&gt;|ルートにするフォルダーのパス|
|-|DefaultSaveFileName|string|デフォルトで表示する保存ファイル名|
|-|ExplorerIcons|[Prism.CommonDialogPack.ExplorerIcons](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerIcons.cs)|アイコン|
|-|TextResource|[Prism.CommonDialogPack.ExplorerBaseTextResource](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerBaseTextResource.cs)|[ExplorerBase](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ViewModels/ExplorerBaseViewModel.cs) に表示するテキスト|

また、同名ファイルが存在する時に保存ボタンを押すと上書き保存するかどうかを確認する Dialog が表示されます。
この確認 Dialog の内容もパラメーターで設定することができます。

![FileSaveDialog002](https://user-images.githubusercontent.com/23732970/198501221-0cb06d36-fdfb-4e80-a45e-18672578a237.png)

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|OverwriteConfirmationTitle|string|タイトル|
|②|OverwriteConfirmationOKButtonText|string|OK ボタンのテキスト|
|③|OverwriteConfirmationCancelButtonText|string|Cancel ボタンのテキスト|
|-|OverwriteConfirmationMessageFunc|Func&lt;string, string&gt;|メッセージ生成関数|

### OverwriteConfirmationMessageFunc について
このパラメーターには上書き保存確認 Dialog で表示するメッセージを生成する Func<string, string> を指定します。
この `Func` には保存するファイルのパスが渡されます。

## Example

```csharp
private void ShowFileSaveDialog(IDialogService dialogService)
{
    Func<string, string> overwriteConfirmationMessageFunc = (x => $"{x} already exists.{Environment.NewLine}Do you want to replace it?");
    var param = new DialogParameters
        {
            { DialogParameterNames.Title, "FileSave" },
            { DialogParameterNames.DefaultSaveFileName, "Sample.txt" },
            { DialogParameterNames.OverwriteConfirmationMessageFunc, overwriteConfirmationMessageFunc },
        };
    dialogService.ShowFileSaveDialog(param, res =>
    {
        string resultMessage;
        if (res.Result == ButtonResult.OK)
        {
            resultMessage = $"Save File Path: {res.SaveFilePath}.";
        }
        else
        {
            resultMessage = "File save canceled.";
        }
        Console.WriteLine(resultMessage);
    });
}
```
