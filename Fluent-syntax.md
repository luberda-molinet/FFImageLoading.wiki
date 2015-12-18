FFImageLoading uses a [Fluent](https://en.wikipedia.org/wiki/Fluent_interface#C.23) syntax to chain calls.

Any request goes through ImageService.LoadFromXxx methods. These return a TaskParameter which offers the Fluent API. The TaskParameter can be configured until `Into` method is called.

Example:
```C#
ImageService.LoadUrl("http://www.funchap.com/wp-content/uploads/2014/05/help-dog-picture.jpg")
.LoadingPlaceholder("loading.png")
.ErrorPlaceholder("error.png")
.Retry(3, 200)
.Into(_imageView);
```

ImageView on iOS is `UIImageView`, on Android: `ImageViewAsync` (`ImageView` derivative) and on Windows: `Image`

For more information about the API visit the relevant pages.