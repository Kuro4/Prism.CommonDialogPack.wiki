フォルダー選択 Dialog です。

![FolderSelectDialog001](https://user-images.githubusercontent.com/23732970/198488374-65021560-e6aa-45b1-97ab-e51e793ab727.png)

## DialogParameters

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|FolderNamePrefixText|string|ファイル名の前に表示されるテキスト|
|②|SelectButtonText|string|選択ボタンのテキスト|
|③|CancelButtonText|string|Cancel ボタンのテキスト|
|④|RootFolders|IEnumerable&lt;string&gt;|ルートにするフォルダーのパス|
|-|ExplorerIcons|[Prism.CommonDialogPack.ExplorerIcons](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerIcons.cs)|アイコン|
|-|TextResource|[Prism.CommonDialogPack.ExplorerBaseTextResource](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ExplorerBaseTextResource.cs)|[ExplorerBase](https://github.com/Kuro4/Prism.CommonDialogPack/blob/master/Prism.CommonDialogPack/ViewModels/ExplorerBaseViewModel.cs) に表示するテキスト|
|-|CanMultiSelect|bool|複数選択可能かどうか|

ExplorerIcons, TextResource については [ExplorerBase](ExplorerBase) を参照してください。

## Example

```csharp
private void ShowSingleFolderSelectDialog(IDialogService dialogService)
{
    var param = new DialogParameters()
    {
        {DialogParameterNames.Title, "SingleFolderSelect" },
    };
    dialogService.ShowFolderSelectDialog(param, res =>
    {
        string resultMessage;
        if (res.Result == ButtonResult.OK)
        {
            resultMessage = res.SelectedPaths != null && res.SelectedPaths.Any()
                                        ? $"Selected Folder: {res.SelectedPaths.First()}."
                                        : "Folder not selected.";
        }
        else
        {
            resultMessage = "Folder select canceled.";
        }
        Console.WriteLine(resultMessage);
    });
}
```