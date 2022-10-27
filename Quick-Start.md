Prism.CommonDialogPack を使用するには、まずエントリポイント(App) で ModuleCatalog と StyleableDialogService を登録します。

``` csharp
public partial class App
{
    protected override Window CreateShell()
    {
        return Container.Resolve<MainWindow>();
    }

    protected override void ConfigureModuleCatalog(IModuleCatalog moduleCatalog)
    {
        base.ConfigureModuleCatalog(moduleCatalog);
        moduleCatalog.AddModule<CommonDialogPackModule>();
    }

    protected override void RegisterRequiredTypes(IContainerRegistry containerRegistry)
    {
        base.RegisterRequiredTypes(containerRegistry);
        containerRegistry.RegisterSingleton<IDialogService, StyleableDialogService>();
    }
}
```

あとは ViewModel で IDialogService から呼び出すだけです。

```csharp
private void ShowNotification(IDialogService dialogService)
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

CommonDialogPack では IDialogService の拡張メソッドを提供しており(`Prism.CommonDialogPack.Extensions.DialogServiceExtensions`)、これを使用することで Dialog の呼び出しを簡単に記述することができます。<br/>
また、Dialog の細かい設定をする場合は `DialogParameters` を使用します。<br/>
`DialogParameters` で指定できる名前は `DialogParameterNames` にまとめてあります。<br/>

``` csharp
private void ShowNotification(IDialogService dialogService)
{
    var param = new DialogParameters()
    {
        { DialogParameterNames.Title, "Title" },
        { DialogParameterNames.Message, "Message" },
        { DialogParameterNames.OKButtonText, "おーけー" },
        { DialogParameterNames.ContentWidth, 600 },
        { DialogParameterNames.ContentHeight, 450 },
        { DialogParameterNames.ResizeMode, System.Windows.ResizeMode.CanResize},
    };
    dialogService.ShowNotificationDialog(param, res =>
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

詳細については各 Dialog の項を参照してください。