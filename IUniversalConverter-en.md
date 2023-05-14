**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# IUniversalConverter interface

Combines the `System.Windows.Data.IValueConverter` and `System.Windows.Data.IMultiValueConverter` interfaces for convenience.

### Methods
`public static object?[] SplitParameter(object? parameter)` - converts the argument to an array according to the following algorithm.
* If the argument is an array, returns the corresponding array,
* otherwise, if the argument is a string, returns a split of that string, using the character `'|'` as the delimiter,
* otherwise, returns an array with the argument as the only element.

**Before:** ([BindingProxyMarkup](BindingProxyMarkup-en)) **Start:** ([Overview](Overview)) **Next:** ([DataSwitch](DataSwitch-en))