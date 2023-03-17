# Класс ParameterizedResourceExtension
Применяется в разметке XAML аналогично `<StaticResource>` или `{StaticResource ResourceKeyValue}`. Действует так же, но при обнаружении в значении некоторых атрибутов символа $ определяет его как начало имени параметра и пытается подставить вместо параметра заданную замену. 
поиск параметров производится:
* В элементах `<Binding>` или `{Binding ... }`
    * `Path`
    * `ElementName`  
    * `ConverterParameter`
* В элементах `<MultiBinding>`
    * `ConverterParameter`
* В элементах `<l:ParameterizedResource>` (предполагается, что объявлен префикс: `xmlns:l="clr-namespace:Net.Leksi.WpfMarkup;assembly=Net.Leksi.WpfMarkupExtension"`)
    * `ResourceKey`

### Свойства
* `ResourceKey` - Получает или задает значение ключа, передаваемое данной статической ссылкой ресурса. Ключ используется для возврата объекта, имеющего соответствующий ключ в словаре ресурсов. Варианты синтаксиса: 
    * в атрибуте - `{l:ParameterizedResource ResourceKeyValue ... }`
    * в элементе:
```
<l:ParameterizedResource ResourceKey="ResourceKeyValue"/>
```
* `Replaces` - массив строк, описывающий подстановки параметров. Наследуется дочерними вызовами `ProvideValue`. При необходимости подстановки используется самое позднее встреченное в графе вызовов `ProvideValue` определение. Варианты синтаксиса: 
    * в атрибуте - `{l:ParameterizedResource ResourceKeyValue, Replaces=$param1:replace1|$param2:replace2... }`
    * в содержимом:
```
<l:ParameterizedResource ResourceKey="ResourceKeyValue">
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
<l:ParameterizedResource ResourceKey="ResourceKeyValue">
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
* `Defaults`массив строк, описывающий подстановки параметров. Не наследуется дочерними вызовами `ProvideValue`. Если для параметра задано значение по умолчанию, то оно подставляется, когда соответствующая подстановка не задана ранее в графе вызовов `ProvideValue`. Варианты синтаксиса: 
    * в атрибуте - `{l:ParameterizedResource ResourceKeyValue, Defaults=$param1:default1|$param2:default2... }`
    * в содержимом:
```
<l:ParameterizedResource ResourceKey="ResourceKeyValue">
    <l:ParameterizedResource.Defaults>
        <x:Array Type="sys:String">
            <sys:String>$param1:default1</sys:String>
            <sys:String>$param2:default2</sys:String>
            ...
        </x:Array>
    </l:ParameterizedResource.Defaults>    
    ...
</l:ParameterizedResource>
```
* `At` - произвольная строковая метка для отслеживания при отладке (смотрите `Verbose` ниже). Варианты синтаксиса: 
    * в атрибуте - `{l:ParameterizedResource ResourceKeyValue, At=AtValue ... }`
    * в элементе:
```
<l:ParameterizedResource ResourceKey="ResourceKeyValue" At="AtValue"/>
```
