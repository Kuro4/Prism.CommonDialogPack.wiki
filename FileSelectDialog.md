ファイル選択 Dialog です。

![FileSelectDialog001](https://user-images.githubusercontent.com/23732970/198430280-7c43a20f-94b5-4d5d-a69f-610a50c54e2b.png)

## DialogParameters

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|FileNamePrefixText|string|ファイル名の前に表示されるテキスト|
|②|Filters|IEnumerable&lt;[Prism.CommonDialogPack.FileFilter](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/FileFilter.cs)&gt;|表示するファイルのフィルター|
|③|SelectButtonText|string|選択ボタンのテキスト|
|④|CancelButtonText|string|Cancel ボタンのテキスト|
|⑤|RootFolders|IEnumerable&lt;string&gt;|ルートにするフォルダーのパス|
|-|ExplorerIcons|[Prism.CommonDialogPack.ExplorerIcons](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerIcons.cs)|アイコン|
|-|TextResource|[Prism.CommonDialogPack.ExplorerBaseTextResource](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerBaseTextResource.cs)|[ExplorerBase](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ViewModels/ExplorerBaseViewModel.cs) に表示するテキスト|
|-|CanMultiSelect|bool|複数選択可能かどうか|

ExplorerIcons, TextResource については [ExplorerBase](ExplorerBase) を参照してください。

### FileFilter について

表示するファイルの拡張子にフィルターをかけることができます。。

```csharp
new FileFilter("All Files (*.*)"),
new FileFilter("Text File (*.txt; *.csv)", new[] { ".txt", ".csv" }),
new FileFilter("Excel File (*.xlsx; *.xlsm; *.xls)", ".xlsx", ".xlsm", ".xls"),
```

使い方はこんな感じで、Text プロパティの文字列が ComboBox に表示され、Extensions プロパティの文字列が実際にフィルターする拡張子となります。<br/>
Extensions が空だとフィルターしません。<br/>

## Example

```csharp
private void ShowSingleFileSelectDialog(IDialogService dialogService)
{
    var param = new DialogParameters()
    {
        {DialogParameterNames.Title, "SingleFileSelect" },
    };
    dialogService.ShowFileSelectDialog(param, res =>
    {
        string resultMessage;
        if (res.Result == ButtonResult.OK)
        {
            resultMessage = res.SelectedPaths != null && res.SelectedPaths.Any()
                                        ? $"Selected File: {res.SelectedPaths.First()}."
                                        : "File not selected.";
        }
        else
        {
            resultMessage = "File select canceled.";
        }
        Console.WriteLine(resultMessage);
    });
}
```