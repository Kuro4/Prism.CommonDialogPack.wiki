通知 Dialog です。

![NotificationDialog001](https://user-images.githubusercontent.com/23732970/198424381-22d2669a-1959-4632-a069-5c636be9c60e.png)

## DialogParameters

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|Message|string|表示するメッセージ|
|②|ButtonText|string|ボタンのテキスト|

## Example

```csharp
private void ShowNotificationDialog(IDialogService dialogService)
{
    string title = "Title";
    string message = "Message";
    dialogService.ShowNotificationDialog(title, message, res =>
    {
        if (res.Result == ButtonResult.OK)
        {
            Console.WriteLine("OK");
        }
        else
        {
            Console.WriteLine("None");
        }
    });
}
```