# Класс ConverterProxy

адаптер, являющийся `MarkupExtension` для конвертеров `IValueConverter` или `IMultiValueConverter`, которые не являются `MarkupExtension` и не могут ими стать, так как уже унаследованы от другого типа, но требуются там, где ожидается `MarkupExtension`. 

Реализует интерфейсы `IValueConverter` и `IMultiValueConverter`.

### Свойства

- `public IValueConverter Converter {get; set;}` - `DependencyProperty` - 

**Раньше:** ([BoolExpressionConverter](BoolExpressionConverter-ru)) **Начало:**([Обзор](Обзор)) **Дальше:**([Демо](Демо))