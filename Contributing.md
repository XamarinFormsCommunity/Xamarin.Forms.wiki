# Contributing

The objective of this fork is simple, to group the efforts of the community to help improve and evolve **Xamarin.Forms**.

Thanks you for your interest in contributing. In this document we'll outline what you need to know about contributing.

## Code of Conduct

Please see the [Code of Conduct](https://github.com/xamarin/Xamarin.Forms/blob/master/CODE_OF_CONDUCT.md).

## Submitting a pull request

For every contribution, you must:

1. Choose a open [Issue](https://github.com/xamarin/Xamarin.Forms/issues).
2. Create a new branch in this [fork](https://github.com/XamarinFormsCommunity). Must call it feature/{id}-{description}.
3. Then start working on it. Follow the style used by the [.NET Foundation](https://github.com/dotnet/corefx/blob/master/Documentation/coding-guidelines/coding-style.md), with two primary exceptions:
	- 	We do not use the private keyword as it is the default accessibility level in C#.
	- 	We use hard tabs over spaces. You can change this setting in Visual Studio via Tools > Options and navigating to Text Editor > C# and selecting the *"Keep tabs"* radio option.

4. Test your code with the supported platforms!. At the moment, iOS, MacOS, UWP, Android are the officially supported platforms by Xamarin. Tizen is supported by Samsung, and WPF and GTK are currently only community supported. You must add support to all officially supported platforms. It would be great to add support to WPF and GTK and even Tizen although it is not a requirement.
5. Add or update a sample for the CoreGallery Sample app.
6. Once done, you can create a PR back to the XamarinFormsCommunity repository. You will receive community and Xamarin.Forms Team feedback.
7. Once that is all good, send the PR directly to the master Xamarin.Forms repository!.

**IMPORTANT:** Read and follow the [Pull Request template](https://github.com/xamarin/Xamarin.Forms/blob/master/PULL_REQUEST_TEMPLATE.md)
