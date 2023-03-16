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

Кроме свойства `ResourceKey` (он же аргумент конструктора в случае употребления синтаксиса `{l:ParameterizedResource «ResourceKey» ... }` важными свойствами являются:
* `Replaces` - массив строк, описывающий подстановки параметров. Варианты синтаксиса: 
    * `{l:ParameterizedResource «ResourceKey», Replaces=$param1:replace1|$param2:replace2... }`
    * 
```
<l:ParameterizedResource ResourceKey="">
</l:ParameterizedResource>
```

