色選択 Dialog です。

![ColorPickerDialog001](https://user-images.githubusercontent.com/23732970/198510221-9c8550b7-4f53-4965-8e18-69ecc90ae1f6.png)

## カスタムカラーの記憶機能
ColorPickerDialog はカスタムカラーの記憶機能を実装しています。
この機能はデフォルトで有効なっており、 `Prism.CommonDialogPack.DialogSettings` の `EnableCustomColorsStorage()` と `DisableCustomColorsStorage()` で有効無効を設定することができます。
※ `DisableCustomColorsStorage()` で機能を無効にした場合でも記憶したカスタムカラーは消去されません。

## Example

```csharp
private void ShowColorPickerDialog(IDialogService dialogService)
{
    dialogService.ShowColorPickerDialog(res =>
    {
        string resultMessage;
        if (res.Result == ButtonResult.OK)
        {
            StringBuilder stringBuilder = new StringBuilder();
            stringBuilder.AppendLine("ColorPicker OK");
            stringBuilder.AppendLine($"RGB: {res.RGB}");
            stringBuilder.AppendLine($"HSV: {res.HSV}");
            stringBuilder.AppendLine($"ColorCode: {res.ColorCode}");
            resultMessage = stringBuilder.ToString();
        }
        else if (res.Result == ButtonResult.Cancel)
        {
            resultMessage = $"ColorPicker canceled.";
        }
        else
        {
            resultMessage = $"ColorPicker {res.Result}.";
        }
        Console.WriteLine(resultMessage);
    });
}
```
