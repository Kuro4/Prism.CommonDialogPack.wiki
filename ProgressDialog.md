進捗表示 Dialog です。

![ProgressDialog001](https://user-images.githubusercontent.com/23732970/198503490-baf735e4-7a81-4891-b000-58cf1023b74f.png)

## DialogParameters

|No.|名前|型|内容|
|:---:|:---:|:---:|:---:|
|①|Message|string|表示するメッセージ|
|③|CancelButtonText|string|Cancel ボタンのテキスト|
|-|IsIndeterminate|bool|進捗状況をバーで表示するかどうか|
|-|Maximum|double|最大値|
|-|Minimum|double|最小値|
|-|IsNotifyProgressComplete|bool|タスク完了時に通知 Dialog を表示するかどうか|
|-|ProgressCompleteNotificationTitle|string|タスク完了時に表示する通知 Dialog のタイトル|
|-|ProgressCompleteNotificationMessage|string|タスク完了時に表示する通知 Dialog のメッセージ|
|-|ProgressCompleteNotificationButtonText|string|タスク完了時に表示する通知 Dialog のOKボタンのテキスト|
|-|ProgressTask|System.Threading.Tasks.Task|進捗具合を通知するタスク|

`IsNotifyProgressComplete` を有効にした場合、タスク完了時に完了通知 Dialog が表示されます。<br/>
②については後述します。<br/>


## 使い方
Progress Dialog は他の Dialog と異なり、使い方が少し特殊で以下の2種類の使い方があります。<br/>

### DialogParameters に ProgressTask を渡す場合

```csharp
private async Task ProgressAsync(int count, IEventAggregator eventAggregator, CancellationToken cancellationToken)
{
    int step = count / 20;
    for (int i = 0; i < count; i += step)
    {
        if (cancellationToken.IsCancellationRequested)
        {
            cancellationToken.ThrowIfCancellationRequested();
        }
        var eventValue = new ProgressEventValue()
        {
            Text = $"{i} / {count}",
            Value = i,
        };
        eventAggregator.GetEvent<ProgressEvent>().Publish(eventValue);
        await Task.Delay(100);
    }
}

private void ShowProgressDialog(IDialogService dialogService, IEventAggregator eventAggregator)
{
    Random random = new Random();
    int count = random.Next(0, 5000);
    var tokenSource = new CancellationTokenSource();
    CancellationToken cancellationToken = tokenSource.Token;
    var task = this.ProgressAsync(count, eventAggregator, cancellationToken);
    var param = new DialogParameters()
    {
        { DialogParameterNames.Message, "Progress..." },
        { DialogParameterNames.Maximum, count },
        { DialogParameterNames.ProgressTask, task},
        { DialogParameterNames.IsNotifyProgressComplete, true },
        { DialogParameterNames.ProgressCompleteNotificationMessage, "Task completed." },
    };
    dialogService.ShowProgressDialog(param, res =>
    {
        string resultMessage;
        if (res.Result == ButtonResult.OK)
        {
            resultMessage = "Progress completed.";
        }
        else if (res.Result == ButtonResult.Cancel)
        {
            tokenSource.Cancel();
            resultMessage = "Progress canceled.";
        }
        else
        {
            tokenSource.Cancel();
            resultMessage = "Progress quit.";
        }
        Console.WriteLine(resultMessage);
        tokenSource.Dispose();
    });
}
```

この使い方の場合は、 `DialogParameters` の `ProgressTask` に進捗を通知する Task を渡します。<br/>
進捗の通知には Prism の `EventAggregator` を使用します。<br/>

```csharp
// 通知する `ProgressEventValue` を生成
var eventValue = new ProgressEventValue()
{
    Text = $"{i} / {count}",
    Value = i,
};
// ProgressEvent を通知
eventAggregator.GetEvent<ProgressEvent>().Publish(eventValue);
```

この `ProgressEventValue` の Text プロパティの値は上記画像での②に表示されます。

### Task 完了時に ProgressCompleteEvent を通知する場合

```csharp
private async Task ProgressAsync(int count, IEventAggregator eventAggregator, CancellationToken cancellationToken)
{
    int step = count / 20;
    for (int i = 0; i < count; i += step)
    {
        if (cancellationToken.IsCancellationRequested)
        {
            break;
        }
        var eventValue = new ProgressEventValue()
        {
            Text = $"{i} / {count}",
            Value = i,
        };
        eventAggregator.GetEvent<ProgressEvent>().Publish(eventValue);
        await Task.Delay(100);
    }
    if (!cancellationToken.IsCancellationRequested)
    {
        eventAggregator.GetEvent<ProgressCompleteEvent>().Publish();
    }
}

private void ShowProgressDialog(IDialogService dialogService, IEventAggregator eventAggregator)
{
    // ProgressCompleteEvent.Publish() can also be used to notify the completion of a task.
    Random random = new Random();
    int count = random.Next(0, 5000);
    var param = new DialogParameters()
    {
        { DialogParameterNames.Message, "Progress..." },
        { DialogParameterNames.Maximum, count },
    };
    var tokenSource = new CancellationTokenSource();
    CancellationToken cancellationToken = tokenSource.Token;
    Dispatcher.CurrentDispatcher.Invoke(async () => await ProgressAsync(count, eventAggregator, cancellationToken));
    dialogService.ShowDialog(DialogNames.ProgressDialog, param, res =>
    {
        string resultMessage;
        if (res.Result == ButtonResult.OK)
        {
            resultMessage = "Progress completed.";
        }
        else if (res.Result == ButtonResult.Cancel)
        {
            tokenSource.Cancel();
            resultMessage = "Progress canceled.";
        }
        else
        {
            tokenSource.Cancel();
            resultMessage = "Progress quit.";
        }
        Console.WriteLine(resultMessage);
    });
}
```

この使い方の場合は、 `DialogParameters` の `ProgressTask` に Task を渡さずに Task を実行し、 `ProgressEvent` で進捗を通知します。<br/>
ProgressDialog 側に Task の完了を通知するため、 Task 完了時には `ProgressCompleteEvent` を発行します。<br/>
この際の非同期処理はUIスレッド上で行う必要があるため、 Dispatcher を使用してください。<br/>