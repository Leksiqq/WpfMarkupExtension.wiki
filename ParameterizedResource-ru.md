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

Свойства:
Кроме свойства `ResourceKey` (он же аргумент конструктора в случае употребления синтаксиса `{l:ParameterizedResource «ResourceKey» ... }` важными свойствами являются:
* `ResourceKey` - Получает или задает значение ключа, передаваемое данной статической ссылкой ресурса. Ключ используется для возврата объекта, имеющего соответствующий ключ в словаре ресурсов. Варианты синтаксиса: 
    * в атрибуте - `{l:ParameterizedResource «ResourceKey» ... }`
    * в элементе:
```
<l:ParameterizedResource ResourceKey="«ResourceKey»"/>
```
* `Replaces` - массив строк, описывающий подстановки параметров. Варианты синтаксиса: 
    * в атрибуте - `{l:ParameterizedResource «ResourceKey», Replaces=$param1:replace1|$param2:replace2... }`
    * в содержимом:
```
<l:ParameterizedResource ResourceKey="«ResourceKey»">
    <x:Array Type="sys:String">
        <sys:String>$param1:replace1</sys:String>
        <sys:String>$param2:replace2</sys:String>
        ...
    </x:Array>
    ...
</l:ParameterizedResource>
```
или
```
<l:ParameterizedResource ResourceKey="«ResourceKey»">
    <l:ParameterizedResource.Replaces>
        <x:Array Type="sys:String">
            <sys:String>$param1:replace1</sys:String>
            <sys:String>$param2:replace2</sys:String>
            ...
        </x:Array>
    </l:ParameterizedResource.Replaces>    
    ...
</l:ParameterizedResource>
```


