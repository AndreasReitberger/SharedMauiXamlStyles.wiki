In order to access the `Resource`s from the library, merge the theme into your `Application.ResourceDictionary`.

```xaml

<?xml version = "1.0" encoding = "UTF-8" ?>
<Application
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:local="clr-namespace:AppBasement"
    xmlns:themes="clr-namespace:AppBasement.Themes"
    
    x:Class="AppBasement.App"
    >
    <Application.Resources>
        <themes:DefaultTheme />
    </Application.Resources>
</Application>
```

The `DefaultTheme`

```xaml
<?xml version="1.0" encoding="utf-8" ?>
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="AppBasement.Themes.DefaultTheme"
    
    xmlns:shared="clr-namespace:AndreasReitberger.Shared;assembly=SharedMauiXamlStylesLibrary"
    >
    <ResourceDictionary.MergedDictionaries>
        <shared:DefaultTheme/>
        <!-- Override colors -->
        <ResourceDictionary Source="/Themes/DefaultColors.xaml" />
        <!-- Item Templates -->
        <ResourceDictionary Source="/Themes/ItemTemplates/ListViewGroupHeaderTemplates.xaml" />
        <ResourceDictionary Source="/Themes/ItemTemplates/ListViewHeaderTemplates.xaml" />
        <ResourceDictionary Source="/Themes/ItemTemplates/ListViewItemTemplates.xaml" />
        <!-- Additional Control Styles -->
        <ResourceDictionary Source="/Themes/Controls/Core/SearchableListView.xaml" />
        <ResourceDictionary Source="/Themes/Controls/Syncfusion/SfBusyIndicator.xaml" />
    </ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
```

**Note**
At the moment there is a bug for .NET MAUI libraries which does not make the `StaticResource`s available in InteliSense.
https://github.com/dotnet/maui/issues/10112
It's recommended to include the whole project into your app, not the nuget.