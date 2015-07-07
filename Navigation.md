# Navigation
Navigation is a fundamental part of building a great app. How a user moves and interacts with your app can make or break a user's experience.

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