# Source
On Android images can be loaded from Internet, Resources, Assets or File.

## Internet
Or from an URL. In this case the image is cached (by default 30 days but there is an optional TimeSpan so you can choose yours).
```C#
ImageService.LoadUrl(urlToImage).Into(_imageView);
```

## Ressources
If you don't know what are resources you can read [Xamarin resources documentation](https://developer.xamarin.com/guides/android/application_fundamentals/resources_in_android/part_1_-_android_resource_basics/).
```C#
ImageService.LoadCompiledResource(fullPathToImage).Into(_imageView);
```

## Assets
If you don't know what are assets you can read [Xamarin asset documentation](https://developer.xamarin.com/guides/android/application_fundamentals/resources_in_android/part_6_-_using_android_assets/).
```C#
ImageService.LoadFileFromApplicationBundle(fullPathToImage).Into(_imageView);
```

## File
When you want to load the image from a file:
```C#
ImageService.LoadFile(fullPathToImage).Into(_imageView);
```