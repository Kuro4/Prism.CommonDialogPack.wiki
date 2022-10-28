確認 Dialog です。

![ConfirmationDialog001](https://user-images.githubusercontent.com/23732970/198426241-377c11ab-6794-455d-997e-255d5976b2fb.png)

## DialogParameters

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|Message|string|表示するメッセージ|
|②|OKButtonText|string|OK ボタンのテキスト|
|③|CancelButtonText|string|Cancel ボタンのテキスト|

## Example

```csharp
private void ShowConfirmationDialog(IDialogService dialogService)
{
    string title = "Title";
    string message = "Message";
    dialogService.ShowConfirmationDialog(title, message, res =>
    {
        if (res.Result == ButtonResult.OK)
        {
            Console.WriteLine("OK");
        }
        else if (res.Result == ButtonResult.Cancel)
        {
            Console.WriteLine("Cancel");
        }
        else
        {
            Console.WriteLine("None");
        }
    });
}
```