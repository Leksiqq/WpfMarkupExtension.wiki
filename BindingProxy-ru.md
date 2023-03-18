# Класс BindingProxy
Универсальный ресурс, который можно использовать в различных ситуациях. 
### Свойства
* `Value` - получает и возвращает любой объект, может быть как целевым свойством, так и источником привязки.
### Примеры
#### Пример 1. 
Разместить ресурс в ресурсах окна, связав его с каким-либо свойством `DataContext` окна. В ресурсах `DataGrid` или `ComboBox` при разметке шаблонов при необходимости получить привязку к этому свойству, не занимаясь поиском `DataContext` окна (так как в шаблонах `DataContext` - это текущий элемент коллекции).

В `MainWindow.xaml.cs`:
```
...
public RemoveCommand RemoveCommand { get; init; }
public ObservableCollection<DataHolder> Datas { get; init; } = new(); 
public bool IsDatasEditable { get; set; }
...
public MainWindow()
{
    DatasViewSource.Source = Datas;
    RemoveCommand = new RemoveCommand(Datas);
    ...
}
```
В словаре ресурсов `MainWindow.xaml`:
```
<Window.Resources>
    <ResourceDictionary>
        ...
        <l:BindingProxy x:Key="RemoveCommand" Value="{Binding RemoveCommand}"/>
        <l:BindingProxy x:Key="IsEditable" Value="{Binding IsDatasEditable}"/>
        ...
    </ResourceDictionary>
</Window.Resources>

```
В шаблоне `DataGrid` в `MainWindow.xaml`:
```
<DataGrid ItemsSource="{Binding DatasViewSource.View}" AutoGenerateColumns="False" Margin="10,10,10,10" 
                          CanUserAddRows="False" x:Name="DataGrid">
    <DataGrid.Resources>
        <DataTemplate x:Key="Actions">
            <StackPanel Orientation="Horizontal">
                <Button Content="➖" Command="{Binding Value, Source={StaticResource RemoveCommand}}" ToolTip="Remove row">
                    <Button.CommandParameter>
                         <MultiBinding Converter="{l:ParameterizedResource DataConverter}" ConverterParameter="RemoveCommandCanExecute">
                             <Binding Path="."/>
                             <Binding Path="Value" Source="{StaticResource IsEditable}"/>
                         </MultiBinding>
                    </Button.CommandParameter>
                </Button>
            </StackPanel>
        </DataTemplate>
    </DataGrid.Resources>
    <DataGrid.Columns>
        ...
        <DataGridTemplateColumn Header="Actions" CellTemplate="{StaticResource Actions}"/>
    </DataGrid.Columns>
</DataGrid>

```
Здесь мы в каждом ряду размещаем кнопку «Удалить», которая связана с командой `RemoveCommand`, которая является свойством окна, а в качестве параметра передаём мультипривязку на текущий элемент коллекции и свойство окна, показывающее, является ли коллекция в данный момент редактируемой.
#### Пример 2. 
