# Интерфейс IUniversalConverter

Комбинирует интерфейсы `System.Windows.Data.IValueConverter` и `System.Windows.Data.IMultiValueConverter` для удобства.

### Методы
`public static object?[] SplitParameter(object? parameter)` - преобразует аргумент в массив по следующему алгоритму.
* Если аргумент является массивом, возвращает соответствующий массив,
* иначе, если аргумент является строкой, возвращает разбиение этой строки, используя символ `'|'` в качестве разделителя,
* иначе, возвращает массив с аргументом в качестве единственного элемента.

**Раньше:** ([BindingProxyMarkup](BindingProxyMarkup-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([DataSwitch](DataSwitch-ru))