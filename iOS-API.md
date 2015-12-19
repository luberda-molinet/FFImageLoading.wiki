# Source
On iOS images can be loaded from Internet or File.

## Internet
When the image is loaded from internet the image is cached on disk (by default 30 days but there is an optional TimeSpan so you can choose yours).
```C#
ImageService.LoadUrl(urlToImage).Into(_imageView);
```

## File
when you want to load the image from a file or application bundle:
```C#
ImageService.LoadFile(fullPathToImage).Into(_imageView);
```
Remark: on iOS both `ImageService.LoadFileFromApplicationBundle` and `ImageService.CompiledResource` have the same effect as `ImageService.LoadFile`.

# WebP image format

WebP is supported on iOS using [WebP.Touch](https://github.com/molinch/WebP.Touch) (included as a Nuget dependency). WebP.Touch is a wrapper around official WebP lib from Google.
**Requested URL or requested file must end with .webp to be correctly decoded.**