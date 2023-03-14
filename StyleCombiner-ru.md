# Класс StyleCombiner

Применяется в разметке XAML аналогично `<Style>`. Имеет атрибут `TargetType` с тем же смыслом. Содержимое состоит из элементов:
* `<Style>`
* `<l:StyleCombiner>` - предполагается, что объявлен префикс: `xmlns:l="clr-namespace:Net.Leksi.WpfMarkup;assembly=Net.Leksi.WpfMarkupExtension"`
* `<StaticResource>` с `ResourceKey`, ссылающимся на `<Style>`или `<l:StyleCombiner>`
* `<l:[ParameterizedResource](ParameterizedResource-ru)>` с `ResourceKey`, ссылающимся на `<Style>`или `<l:StyleCombiner>` (