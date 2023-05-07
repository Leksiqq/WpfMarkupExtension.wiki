# Интерфейс IUniversalConverter

Реализует методы интерфейсов System.Windows.Data.IValueConverter и System.Windows.Data.IMultiValueConverter как методы по умолчанию, и определяет соотвествующие собственные:
```
object Convert(object value, Type targetType, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
object ConvertBack(object value, Type targetType, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
object ConvertMulti(object[] values, Type targetType, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
object[] ConvertMultiBack(object value, Type[] targetTypes, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
```
При этом предполагается, что исходный `parameter` - не `null` и непустой массив, который преобразуется в `object selector` и `Dictionary<string, object?> parameters` по следующему правилу:

- Если `parameter` является строкой, содержащей символы `|`, то `parameters` - массив строк после разбиения по этому символу.
- Если `parameter` не является массивом, то он заменяется массивом из одного элемента `parameter`.
- Если `parameter` (возможно, после замены массивом) является `BindingProxy[]`, то `parameters` - словарь с элементами `{<Key>, ((BindingProxy)parameter).Value}`, где `<Key>` - либо `((BindingProxy)parameter).Name`, если определено, либо `<порядковый номер элемента>.ToString()`.
- Иначе, массив объектов заменяется на массив строковых представлений этих объектов, а `parameters` - словарь с элементами `{<Key>, <Value>}`, где 
    - Если элемент содержит символ `:`, то `<Key> - подстрока до `:`, а `&lt;Value&gt;` - подстрока после первого `:`.
    - Иначе -  `<Key> -  `<порядковый номер элемента>.ToString()`, а `&lt;Value&gt;` - сам элемент.
- `selector` принимает значение первого встреченного элемента.



**Раньше:** ([BindingProxyMarkup](BindingProxyMarkup-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([DataSwitch](DataSwitch-ru))