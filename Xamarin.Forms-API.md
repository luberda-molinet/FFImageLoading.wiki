FFImageLoading for Forms has a `CachedImage` - a direct `Image` class replacement. It's used just the same but it has some additional properties: 

# Basic Example

## C# 
```C#
var cachedImage = new CachedImage() {
	HorizontalOptions = LayoutOptions.Center,
	VerticalOptions = LayoutOptions.Center,
	WidthRequest = 300,
	HeightRequest = 300,
	CacheDuration = TimeSpan.FromDays(30),
	DownsampleToViewSize = true,
	RetryCount = 0,
	RetryDelay = 250,
	TransparencyEnabled = false,
	LoadingPlaceholder = "loading.png",
	ErrorPlaceholder = "error.png",
	Source = "http://loremflickr.com/600/600/nature?filename=simple.jpg",
};
```
## XAML
```XML
<?xml version="1.0" encoding="UTF-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms" xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" 
	x:Class="FFImageLoading.Forms.Sample.Pages.XamlSimpleExamplePage"
	xmlns:ffimageloading="clr-namespace:FFImageLoading.Forms;assembly=FFImageLoading.Forms"
    Title="Basic XAML Example">
	<ContentPage.Content>
		<ffimageloading:CachedImage HorizontalOptions="Center" VerticalOptions="Center"
			WidthRequest="300" HeightRequest="300"
			DownsampleToViewSize="true"
			Source = "http://loremflickr.com/600/600/nature?filename=simple.jpg">
		</ffimageloading:CachedImage>
	</ContentPage.Content>
</PFContentPage>
```
# Properties
## Image Sources properties
### Source
ImageSource property. It supports `UriImageSource`, `FileImageSource` and `StreamImageSource`.
### LoadingPlaceholder
ImageSource property. If set, a loading placeholder is shown while loading. It supports `UriImageSource`, `FileImageSource` and `StreamImageSource`.
### ErrorPlaceholder
ImageSource property. If set, if error occurs while loading image, an error placeholder is shown. It supports `UriImageSource`, `FileImageSource` and `StreamImageSource`.
## Image downloading properties
### RetryCount (`int`, default: `3`)
TODO
### RetryDelay (`int`, default: `250`)
TODO
### CacheDuration (`Timespan `, default: `TimeSpan.FromDays(90)`)
TODO
## Downsampling properties
### DownsampleWidth (`int`, default: `0`)
TODO
### DownsampleHeight (`int`, default: `0`)
TODO
### DownsampleUseDipUnits (`bool`, default: `false`)
TODO
### DownsampleToViewSize (`bool`, default: `false`)
TODO
## Transformations properties
### Transformations (`List<ITransformation>`, default: `null`)
TODO
## Other properties
### TransparencyEnabled (`bool?`, default: `null`)
TODO
### FadeAnimationEnabled (`bool?`, default: `null`)
TODO


# Methods
## Instance methods
### `Cancel()`
TODO
### `GetImageAsJPG(int quality, int desiredWidth = 0, int desiredHeight = 0)`
TODO
### `GetImageAsPNG(int quality, int desiredWidth = 0, int desiredHeight = 0)`
TODO

## Static methods
### `CachedImage.ClearCache(Cache.CacheType cacheType)`
TODO
### `CachedImage.InvalidateCache(string key, Cache.CacheType cacheType)`
TODO

# Events
### Success
TODO
### Error
TODO
### Finish
TODO