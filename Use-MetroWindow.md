`IDialogService` でホストする Window を [MahApps.Metro](https://mahapps.com/) の `MetroWindow` に変更する方法について解説します。<br/>
`IDialogService` でホストする Window の変更方法については、[公式ドキュメント](https://prismlibrary.com/docs/wpf/dialog-service.html)にも記述されています。<br/>

## 1. ホストする Window の作成
まずは ホストする Window を作成します。

```xaml
<metro:MetroWindow x:Class="Hoge.Views.MetroDialogWindow"
                   xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                   xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                   xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
                   xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
                   xmlns:metro="http://metro.mahapps.com/winfx/xaml/controls"
                   mc:Ignorable="d"
                   Title="{Binding Title}">
</metro:MetroWindow>
```

**この際、 `Title` プロパティをバインディングを設定してください。**<br/>

```csharp
public partial class MetroDialogWindow : MetroWindow, IDialogWindow
{
    public IDialogResult Result { get; set; }

    public MetroDialogWindow()
    {
        InitializeComponent();
    }
}
```

**コードビハインド側では `IDialogWindow` を実装します。**<br/>

## 2. MahApps.Metro のスタイルとテーマの設定
`App.xaml` で MahApps.Metro のスタイルとテーマを設定します。<br/>

```xaml
<Application x:Class="SampleApp"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml">
  <Application.Resources>
    <ResourceDictionary>
      <ResourceDictionary.MergedDictionaries>
        <!-- MahApps.Metro resource dictionaries. Make sure that all file names are Case Sensitive! -->
        <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Controls.xaml" />
        <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Fonts.xaml" />
        <!-- Theme setting -->
        <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Themes/Light.Blue.xaml" />
      </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
  </Application.Resources>
</Application>
```

## 3. ホストする Window の登録
`App.xaml.cs` の `RegisterTypes` をオーバーライドし、 `IContainerRegistry.RegisterDialogWindow<TWindow>()` で DialogWindow を登録します。<br/>

```csharp
public partial class App
{
    protected override Window CreateShell()
    {
        return Container.Resolve<MainWindow>();
    }

    protected override void RegisterTypes(IContainerRegistry containerRegistry)
    {
        containerRegistry.RegisterDialogWindow<MetroDialogWindow>();
    }
}
```

以上でホストする Window を変更することができます。<br/>
Window の Title プロパティのバインディングと、コードビハインドでの `IDialogWindow` の実装を忘れやすいので注意してください。<br/>