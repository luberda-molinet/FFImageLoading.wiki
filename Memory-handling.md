FFImageLoading image service preserves in heap memory every image newly downloaded from url.
In order to avoid application crash, you should reclaim memory in low memory situations.

**Android**
public override void OnTrimMemory([GeneratedEnum] TrimMemory level)
{
	**ImageService.Instance.InvalidateMemoryCache();**
	GC.Collect(GC.MaxGeneration, GCCollectionMode.Forced);
	base.OnTrimMemory(level);
}
For apps that use a lot of images, to have a all of them in memory you should use android:largeHeap="true" in AndroidManifest.xml.
Memory usage fine tuning can be made by adding mono config parameters as stated [here](https://developer.xamarin.com/guides/android/advanced_topics/garbage_collection/#Configuration).