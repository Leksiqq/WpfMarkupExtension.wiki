# class BoolExpressionConverter

неполная реализация интерфейса `IMultiValueConverter`, в котором реализован метод `object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)`, которому передаётся массив `bool` значений `values` и строка, описывающая Булево выражение над ними, в качестве `parameter`. Возвращает результат вычисления выражения.

**Раньше:** ([DataSwitch](DataSwitch-ru)) **Начало:**([Обзор](Обзор)) **Дальше:**([DataGridManager](DataGridManager-ru))