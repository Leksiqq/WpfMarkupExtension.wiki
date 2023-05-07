**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# IUniversalConverter interface

Implements the methods of the System.Windows.Data.IValueConverter and System.Windows.Data.IMultiValueConverter interfaces as default methods, and defines the appropriate native ones:
```
object Convert(object value, Type targetType, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
object ConvertBack(object value, Type targetType, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
object ConvertMulti(object[] values, Type targetType, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
object[] ConvertMultiBack(object value, Type[] targetTypes, object selector, Dictionary<string, object?> parameters, CultureInfo culture);
```
This assumes that the original `parameter` is not `null` and a non-empty array, which is converted to `object selector` and `Dictionary<string, object?> parameters` according to the following rule:

- If `parameter` is a string containing the characters `|`, then `parameters` is an array of strings after splitting on that character.
- If `parameter` is not an array, then it is replaced by an array of one `parameter` element.
- If `parameter` (possibly after array replacement) is `BindingProxy[]`, then `parameters` is a dictionary with elements `{<Key>, ((BindingProxy)parameter).Value}`, where `<Key>` - either `((BindingProxy)parameter).Name`, if defined, or `<element ordinal>.ToString()`.
- Otherwise, the array of objects is replaced with an array of string representations of these objects, and `parameters` is a dictionary with elements `{<Key>, <Value>}`, where
     - If the element contains the character `:`, then `<Key> is the substring before the `:`, and `&lt;Value&gt;` is the substring after the first `:`.
     - Otherwise, `<Key> is `&lt;element number&gt;.ToString()`, and `&lt;Value&gt;` is the element itself.
- `selector` takes the value of the first element encountered.



**Before:** ([BindingProxyMarkup](BindingProxyMarkup-en)) **Start:** ([Overview](Overview)) **Next:** ([DataSwitch](DataSwitch-en))