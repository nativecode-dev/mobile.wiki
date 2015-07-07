# Recipe

## (PCL) Create a Bootstrapper
We need to first create a bootstrapper for our app that knows how to knows how to initialize the app for us, including dependencies and other facilities needed. Let's create a `AppBoostrapper` class to handle this in our PCL project. We'll be using the built-in `FormsDependencyAdapter` which relies on [SimpleInjector](https://simpleinjector.org/index.html).
```csharp
public class AppBootstrapper : Bootstrapper
{
    protected override DependencyAdapter CreateDependencyAdapter()
    {
        return new FormsDependencyAdapter();
    }

    protected override void InternalInitialize()
    {
        this.RegisterViews();
    }

    private void RegisterViews()
    {
        // We'll take a look at this later.
        PresentationFactoryRegistry.Register<ArticleView, ArticleViewModel>(this.DependencyAdapter);
    }
}
```

## (PCL) Create an App class
Next, we need to create our main App class that derives from `Application` and initialize our bootstrapper.
```csharp
public class App : Application
{
    private readonly AppBootstrapper bootstrapper;
    public App()
    {
        this.bootstrapper = new AppBootstrapper();
        this.bootstrapper.Initialize();
    }
}
```

## (PCL) Create a ViewModel
Next, we need to create a `NavigableViewModel`-derived class that does something in the UI.
``` csharp
public class ArticleViewModel : NavigableViewModel
{
    public ArticleViewModel()
    {
        this.ViewNextArticle = new Command(() => this.Navigator.Push<ArticleViewModel>());
    }
    public string ArticleText { get; set; }
    public ICommand ViewNextArticle { get; private set; }
}
```

## (PCL) Create a View
Next, we need to create a view that binds to our `ArticleViewModel` instance. We'll call it `ArticleView`.
```xaml
<?xml version="1.0" encoding="utf-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms" xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="Demo.Views.ArticleView" IsBusy="{Binding IsBusy}" Title="{Binding Title}">
  <ScrollView Padding="20">
    <Label Text="{Binding Text}" VerticalOptions="FillAndExpand" HorizontalOptions="FillAndExpand" />
  </ScrollView>
</ContentPage>
```

## (PCL) Register the View and ViewModel binding.
Next, we need to register our View and ViewModel with the current DI framework. Note that we're doing this inside of a IDependencyModule in order to get access to the registrar.
```csharp
PresentationFactoryRegistry.Register<ArticleView, ArticleViewModel>(registrar);
```
