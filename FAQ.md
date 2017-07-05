# FAQ

## When fling or scrolling listview, images are recycled, user can see the old image before the new one loads (about 0.5 ~2 seconds), causing flicker and unpleasant artifacts for the user. How to avoid it?


Two solutions: 

- Set any placeholder
- Set image source to null before loading actual image:

Xamarin.Forms: 

```C#
cachedImage.Source = null;
```

Native:

```C#
ImageService.Instance.LoadFile(null).Into(imageView);
```
## I try FFImageloading with gif in my Xamarin.forms projects in Android device work very well, but in device iOS the gif is very slow why?