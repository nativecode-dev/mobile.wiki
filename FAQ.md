### What are dependency modules?
Dependency modules implement the [`IDependencyModule`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Dependencies/IDependencyModule.cs) interface and provides a method to register dependencies in different assemblies. When bootstrapping your app, you'll want to have your Android or iOS app register a collection of `IDependencyModule` instances so that the [`Bootstrapper`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Bootstrapper.cs) knows when to initialize dependency registrations.

### How do I provide translations?
The [`Translator`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Localization/Translator.cs) class has a static instance you can use or you can inject the [`ITranslator`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Localization/ITranslator.cs) interface into your constructors. The `Translator` class uses a [`ITranslationProvider`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Localization/ITranslationProvider.cs) implementation that translates keys into text. By default, a [`DefaultTranslationProvider`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Localization/DefaultTranslationProvider.cs) is registered that simply echoes the key. For your app, you will want to create a class that implements the `ITranslationProvider` interface and returns a translation string. Usually, this is done with a RESX file and initialization a `ResourceManager`. You'll want to register your implementation and bind it to `ITranslationProvider` either in a `IDependencyModule` or override the `Bootstrapper.InternalInitialize` method.

```csharp
// From Bootstrapper.InternalInitialize:
this.DependencyAdapter.Register<ITranslationProvider, MyResourceTranslationProvider>();

// From IDependencyModule.RegisterDependencies:
registrar.Register<ITranslationProvider, MyResourceTranslationProvider>();
```

Once registered, you can either translate in code with `Translator.Translate` or use the markup extension in a binding with `{mx:Translate SomeTranslationKey}` in your XAML.

### How do I initialize my ViewModel before binding to a view?
Every [Push](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Presentation/IViewModelNavigator.cs) and [PushModel](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Presentation/IViewModelNavigator.cs) method has an override with a `Action<TViewModel>` initializer. This allows you to initialize your ViewModel before it's bound to a View.

```csharp
this.Navigator.PushAsync<SomeViewModel>(x => x.SomeProperty = "SomeValue");
```