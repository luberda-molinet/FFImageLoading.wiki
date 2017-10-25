# ImageViewAsync
Unlike Picasso you cannot use FFImageLoading with standard ImageViews. Instead simply load your images into ImageViewAsync instances. Updating your code is very easy since ImageViewAsync inherits from ImageView.

# ProGuard configuration file

If you experience any problems add this to ProGuard configuration file:

```
-keep class ffimageloading.cross.** { *; }
-keep class FFImageLoading.** { *; }
```

# Transparency
By default, on Android, images are loaded without transparency channel. This allows saving 50% of memory since 1 pixel uses 2 bytes instead of 4 bytes in RGBA. This is overridable for all images using `ImageService.Instance.Initialize(loadWithTransparencyChannel:true)` or, per image request, by explicitly setting `TaskParameter.TransparencyChannel(true or false)`.

# Source
On Android images can be loaded from Internet, Resources, Assets or File.

## Internet
When the image is loaded from internet the image is cached on disk (by default 30 days but there is an optional TimeSpan so you can choose yours).
```C#
ImageService.Instance.LoadUrl(urlToImage).Into(_imageView);
```

## Resources
If you don't know what are resources you can read [Xamarin resources documentation](https://developer.xamarin.com/guides/android/application_fundamentals/resources_in_android/part_1_-_android_resource_basics/).
```C#
ImageService.Instance.LoadCompiledResource(nameOfResource).Into(_imageView);
```

## Assets
If you don't know what are assets you can read [Xamarin asset documentation](https://developer.xamarin.com/guides/android/application_fundamentals/resources_in_android/part_6_-_using_android_assets/).
```C#
ImageService.Instance.LoadFileFromApplicationBundle(fullPathToImage).Into(_imageView);
```

## File
When you want to load the image from a file:
```C#
ImageService.Instance.LoadFile(fullPathToImage).Into(_imageView);
```

## Stream
The image can be loaded from an existing Stream. Pleas note: In this case the image is only cached in memory when custom key is provided. Please note that the Stream is automatically closed.
```C#
ImageService.Instance.LoadStream((token) => { return SomeMethodWhichReturnsStream(token); }).Into(_imageView);
```