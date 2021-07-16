# iOS and Android

```C#
HttpClient httpClient = new HttpClient();
httpClient.DefaultRequestHeaders.AcceptEncoding.Add(new StringWithQualityHeaderValue("gzip"));
ImageService.Instance.Initialize(new Configuration
{
	HttpClient = httpClient
});
```

See this: https://github.com/luberda-molinet/FFImageLoading/issues/441#issuecomment-271714973