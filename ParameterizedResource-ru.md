# Класс ParameterizedResourceExtension
Применяется в разметке XAML аналогично `<StaticResource>` или `{StaticResource «ResourceKey»}`. Действует так же, но при обнаружении в значении некоторых атрибутов символа $ определяет его как начало имени параметра и пытается подставить вместо параметра заданную замену. 
поиск параметров производится:
* В элементах `<Binding>` или `{Binding ... }`
    * `Path`
    * `ElementName`  
    * `ConverterParameter`
* В элементах `<MultiBinding>`
    * `ConverterParameter`
* В элементах `<l:ParameterizedResource>` (предполагается, что объявлен префикс: `xmlns:l="clr-namespace:Net.Leksi.WpfMarkup;assembly=Net.Leksi.WpfMarkupExtension"`)
    * `ResourceKey`

