# NativeCode Mobile Framework

## Project Goals
The NativeCode Mobile Framework aims to be the swiss-army knife needed to build cross-platform mobile apps. By unifying the framework across Xamarin.Android, Xamarin.iOS, and Xamarin.Forms, it provides a single set of development patterns.

Below are some of the tenets that we want to strive for in the framework.

- Minimal framework setup and configuration.
- None to minimal amount of code-behind in views.
- Clean separation of View and ViewModel with each able to live in separate assemblies.
- Navigation from ViewModel to ViewModel.
- Smarter navigation when using `NavigationPage` or `MasterDetailPage`.

Below are some of the features that are built into the framework.

- Abstracted concurrent collections through [`ICollectionFactory`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Collections/ICollectionFactory.cs).
- Built-in app bootstrapping for consolidated app initialization.
- Built-in extensible dependency injection using constructors.
- Built-in abstracted logging.
- Built-in localization support through code and binding.
- Built-in background processing.
- Built-in platform services like [`IDeviceInformant`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Platform/IDeviceInformant.cs) and [`IStorageProvider`](https://github.com/nativecode-dev/mobile/blob/master/src/NativeCode.Mobile.Core/Platform/IStorageProvider.cs).

## Packages

### Platform agnostic packages
- [NativeCode.Mobile.Core](https://www.nuget.org/packages/NativeCode.Mobile.Core/)

### Xamarin packages
- [NativeCode.Mobile.Core.Droid](https://www.nuget.org/packages/NativeCode.Mobile.Core.Droid/)

### Xamarin.Forms packages
- [NativeCode.Mobile.Core.XamarinForms](https://www.nuget.org/packages/NativeCode.Mobile.Core.XamarinForms/)
- [NativeCode.Mobile.Core.XamarinForms.Droid](https://www.nuget.org/packages/NativeCode.Mobile.Core.XamarinForms.Droid/)
