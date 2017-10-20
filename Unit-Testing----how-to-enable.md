If you want to use FFImageLoading in unit tests scenarios (using mock platform implementation), you have to enable it first - otherwise you'll get an exception. It's as easy as:

```C#
ImageService.EnableMockImageService = true;
```

Sample test case is here: [ImageServiceBaseTests.cs](https://github.com/luberda-molinet/FFImageLoading/blob/master/source/Tests/FFImageLoading.Tests/ImageService/ImageServiceBaseTests.cs)