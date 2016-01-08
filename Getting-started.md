### 1) Create project
* Get the latest WPFToastNotification release and unzip its contents to disk or install the [WPFNotification](https://www.nuget.org/packages/WPFNotification) package using NuGet.
* Open Visual Studio and create a new WPF Application project.
* Add an assembly reference to WPFNotification.dll, then in your App.xaml append the "**ResourceDictionary.MergedDictionaries**" with this line `**<ResourceDictionary Source="/WPFNotification;component/Assets/NotificationUI.xaml" />**`.

> **notice that :** If you install [WPFNotification](https://www.nuget.org/packages/WPFNotification) package using NuGet, Automatically it will do this step for you.

 