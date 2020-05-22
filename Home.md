Welcome to the FragmentManager wiki!
Пакет предназначен для упрощения работы с wpf приложениями по паттерну MVVM.
Приложен простой пример связи View с ViewModel.
Заменить в App.xaml Application на fragmentManager c вызовом ConfigurableApplication.
**Пример:**
`<fragmentManager:ConfigurableApplication x:Class="Example.App"`
             `xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"`
             `xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"`
             `xmlns:local="clr-namespace:Example"`
             `xmlns:fragmentManager="clr-namespace:FragmentManager;assembly=FragmentManager">`
    `<Application.Resources>         `
    `</Application.Resources>`
`</fragmentManager:ConfigurableApplication>`

В App.xaml.cs переопределить содержимое.
**Пример:**

`public partial class App`
    `{`
        `private void ConfigureApp()`
        `{`
            `this.UseDataTemplatesBuilderByAttributes();`
            `this.UseShuriken();`
        `}`
        `protected override void OnStartup(StartupEventArgs e)`
        `{`
            `base.OnStartup(e);`
            `ConfigureApp();`
            `MainWindow = AppContainer.Resolve<MainWindow>();`
            `if (MainWindow != null)`
            `{`
                `MainWindow.DataContext = AppContainer.Resolve<MainFragmentViewModel>();`
                `MainWindow.Show();`
            `}`
        `}`
        `protected override void ConfigureContainer(ContainerBuilder builder)`
        `{`
            `this.ForceLoadAssemblies();`
            `builder.Register(context => new MainWindow()).SingleInstance();`
        `}`
    `}`

Каждая ViewModel помечается атрибутом View с типом View:
**Пример:** [View(typeof(TestView))]
В свою очередь для вызова фрагмента необходимо вызвать CreateFragment с указанием ключа string.
**Пример:**
FragmentService.CreateFragment<TestViewModel>("First");
В XAML указать ContentControl с привязкой данного ключа:
**Пример:**
`<ContentControl Grid.Column="1"`
                `Content="{Binding FragmentService.Fragments[First]}"/>`

**Библиотека включает в себя Autofac и Shuriken, что позволяет уйти от INotifyPropertyChanged и использовать DependencyInjection в проекте без прямой инициализации Autofac.**

