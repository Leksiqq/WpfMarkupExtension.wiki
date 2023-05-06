# Класс BindingProxyMarkup
Используется, когда необходимо разместить значение привязки там, где требуется расширение разметки.
### Свойства
`BindingProxy` - объект типа `BindingProxy` содержащий привязку.
### Примеры
#### Пример 1. 
Пусть нам нужно использовать конкретный экземпляр конвертера или, в зависимости от каких-то условий, разные конвертеры.

В `SomeWindow.xaml.cs`:
```
...
public IValueConverter Converter { get; init; }

public AboutConverter(IValueConverter converter)
{
    Converter = converter;
    InitializeComponent();
}
...
```

В `SomeWindow.xaml`:
```
<Window.Resources>
    <ResourceDictionary>
        <l:BindingProxy Value="{Binding Converter}" x:Key="ConverterProxy"/>
        <l:BindingProxyMarkup x:Key="Converter" BindingProxy="{StaticResource ConverterProxy}"/>
    </ResourceDictionary>
</Window.Resources>
<StackPanel Orientation="Horizontal">
    <TextBlock Text="Используется " 
                   Foreground="{Binding Converter={StaticResource Converter}, ConverterParameter=Color}"/>
    <TextBlock Text="{Binding Converter, Converter={StaticResource Converter}, ConverterParameter=Type}"
                   Foreground="{Binding Converter={StaticResource Converter}, ConverterParameter=Color}"/>
</StackPanel>

```
Этот пример взят из [Демо](Demo-ru)

**Раньше:** ([BindingProxy](BindingProxy-ru)) **Начало:**([Обзор](Обзор)) **Дальше:**([IUniversalConverter](IUniversalConverter-ru))