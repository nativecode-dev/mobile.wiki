# Navigation
Navigation is a fundamental part of building a great app. How a user moves and interacts with your app can make or break a user's experience.

For an example to get up and running with the important parts of the framework, please see the [Simple App Recipe](https://github.com/nativecode-dev/mobile/wiki/Simple-App-Recipe).

## Principals
Below we'll discuss the guiding principals the framework adheres to in order to provide a consistent API, allowing you to build apps the same way every time. If you're coming from another framework like [MVVMCross](https://github.com/MvvmCross/MvvmCross) or the navigation provided by [XLabs](https://github.com/XLabs/Xamarin-Forms-Labs), you might find these philosophies differ greatly.

### Navigation by ViewModel
The MVVM pattern seems to have a lot of discussions around specific types of implementations of the general pattern. Some argue that navigation should be handled by Views while others argue that ViewModels should be responsible for navigation. Our library follows the navigation by ViewModel philosophy based on the fact that Views should only be aware of bindings from a ViewModel and ViewModels should have no notion of the view itself.

As such, navigation within the framework is handled by ViewModel. You'll find all of the standard Forms INavigation methods have been replaced by the IViewModelNavigator methods. For instance, when pushing to a new view, the method is `PushAsync<TViewModel>`. This allows the underlying `PresentationFactory` to create a view (Page), bind the ViewModel and call the underlying INavigation method.

**Views Should Only Know About Bindable Properties**

This is a basic principal within the framework. The BindingContext of a view should be the ViewModel that provides the bindings necessary to drive the UI. As such, only properties that can be bound should be exposed to the View from the ViewModel. ViewModels should not create controls nor interact with them.

**ViewModels Should Never Know About Views**

ViewModels should not know about the controls on a view nor be able to interact directly with it. This allows a great deal of separation between the logic of a screen is displayed versus how a screen behaviors. Views define the controls and display constructs while ViewModels define the behavior. As such, the framework tries it's hardest to avoid allowing you direct interaction with any controls on the view. Our recommendation is that developers use a separate assembly to contain all of their Views separate from their ViewModels.

**ViewModels Should Handle Navigation**

ViewModels should handle navigation because navigation is a behavior within the app. Clicking on a button should fire a `Command` that knows what to do in response to that event. Hence, the NavigableViewModel class provides a `IViewModelNavigator` instance to allow `Command`s to change views and automatically bind ViewModels to the new View.

**Avoid using `NavigationPage` and prefer `WithNavigation`**

Avoid using a `NavigationPage` and instead prefer to push pages using the `WithNavigation` extension. You can use the extension method with any page and should prefer it because it knows how to handle opening/closing the drawer for `MasterDetailPage`s.

### Presentation

Within the core Presentation namespace, you'll find the following types defined:
- [IViewModelNavigator](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Presentation/IViewModelNavigator.cs)
- [IViewModelNavigatorProvider](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Presentation/IViewModelNavigatorProvider.cs)
- [ViewModel](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Presentation/ViewModel.cs)
- [NavigableViewModel](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Presentation/ViewModel.cs)

**ViewModel**

The `ViewModel` class represents the most basic form of a ViewModel. We take advantage of the [Fody PropertyChanged](https://github.com/Fody/PropertyChanged) library in order to implement the `INotifyPropertyChanged` at compile-time while avoiding boilerplate code. When you import the NuGet package, it should automatically add this package as a requirement as well as provide a **FodyWeavers.xml** file. The class makes a Title and IsBusy property available to all derived types that can be bound to the view.

**NavigableViewModel**

The `NavigableViewModel` is a `ViewModel`-derived type that includes support for navigation. As such, it supports the use of the `IViewModelNavigator` and `IViewModelNavigatorProvider` interfaces. When instantiated, it will resolve a dependency to `IViewModelNavigatorProvider` through a service location call in the constructor. Once the dependency is resolved, the Navigator property makes use of this factory in order to retrieve the current `IViewModelNavigator` instance available for the current context. No matter if you use `NavigationPage`s, `MasterDetailPage`s, or a combination of both, the default implementation will know how to resolve the correct one for the current context.

You should use the `NavigableViewModel` more often than the `ViewModel` class as most ViewModels will want to provide navigation of some sort. Only for data that lives in a collection should derive from `ViewModel` and only if they have no need to navigate.

**PresentationFactoryRegistry**

The `PresentationFactoryRegistry` static instance allows registration with the current DI container of View and ViewModel bindings. Simply call one of the `PresentationFactoryRegistry.Register` (either generic or non-generic) and it will create a binding that gets resolved when the `IViewModelNavigator` needs to Push/Pop ViewModels.

**PresentationFactory**

Rarely needed as most of the time you should use the **Navigator** property on the `NavigableViewModel` to move around your app. But should you have an instance where you want a `Page` instance directly that's been resolved and bound, you can use the `PresentationFactory.GetViewFor<TViewModel>` method to get a `Page` that you can then set.