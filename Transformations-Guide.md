# Transformations

Xamarin.Forms Transformations examples here: https://github.com/luberda-molinet/FFImageLoading/tree/master/samples/ImageLoading.Forms.Sample/Shared/Pages/Transformations

## BlurredTransformation

```C#
public BlurredTransformation(double radius)
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_BlurredTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_BlurredTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_BlurredTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_BlurredTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_BlurredTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_BlurredTransformation.png)

## CircleTransformation

```C#
public CircleTransformation()

public CircleTransformation(double borderSize, string borderHexColor)
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_CircleTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_CircleTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_CircleTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_CircleTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_CircleTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_CircleTransformation.png)

## ColorSpaceTransformation

```C#
public ColorSpaceTransformation(float[][] rgbawMatrix)
```

Included sample matrices:
- `FFColorMatrix.GrayscaleColorMatrix`
- `FFColorMatrix.InvertColorMatrix`
- `FFColorMatrix.SepiaColorMatrix`
- `FFColorMatrix.BlackAndWhiteColorMatrix`
- `FFColorMatrix.PolaroidColorMatrix`
- `FFColorMatrix.WhiteToAlphaColorMatrix`

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_ColorSpaceTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_ColorSpaceTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_ColorSpaceTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_ColorSpaceTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_ColorSpaceTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_ColorSpaceTransformation.png)

#### ColorToMatrix
There is also an extension method to allow any color to be converted into a `float[][]`. The use of this is very simple for example: `Xamarin.Forms.Color.Red.ColorToMatrix()`

This will return the multidimensional float array necessary for the `ColorSpaceTransformation` constructor. There is an optional parameter as well to specify the brightness, for example: `Xamarin.Forms.Color.Blue.ColorToMatrix(0.2f)`

You can supply a positive float value to brighten up the image, or a negative float value to darken the image. You just need to include `FFImageLoading.Forms` in your project.

## CornersTransformation

```C#
public CornersTransformation(double cornersSize, CornerTransformType cornersTransformType)

public CornersTransformation(double topLeftCornerSize, double topRightCornerSize, double bottomLeftCornerSize, double bottomRightCornerSize, 
	CornerTransformType cornersTransformType)
	
public CornersTransformation(double cornersSize, CornerTransformType cornersTransformType, double cropWidthRatio, double cropHeightRatio)

public CornersTransformation(double topLeftCornerSize, double topRightCornerSize, double bottomLeftCornerSize, double bottomRightCornerSize, 
	CornerTransformType cornersTransformType, double cropWidthRatio, double cropHeightRatio)
	
[Flags]
public enum CornerTransformType
{
	TopLeftCut = 0x1,
	TopRightCut = 0x2,
	BottomLeftCut = 0x4,
	BottomRightCut = 0x8,

	TopLeftRounded = 0x10,
	TopRightRounded = 0x20,
	BottomLeftRounded = 0x40,
	BottomRightRounded = 0x80,

	AllCut = TopLeftCut | TopRightCut | BottomLeftCut | BottomRightCut,
	LeftCut = TopLeftCut | BottomLeftCut,
	RightCut = TopRightCut | BottomRightCut,
	TopCut = TopLeftCut | TopRightCut,
	BottomCut = BottomLeftCut | BottomRightCut,

	AllRounded = TopLeftRounded | TopRightRounded | BottomLeftRounded | BottomRightRounded,
	LeftRounded = TopLeftRounded | BottomLeftRounded,
	RightRounded = TopRightRounded | BottomRightRounded,
	TopRounded = TopLeftRounded | TopRightRounded,
	BottomRounded = BottomLeftRounded | BottomRightRounded,
}
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_CornersTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_CornersTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_CornersTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_CornersTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_CornersTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_CornersTransformation.png)

## CropTransformation

```C#
public CropTransformation(double zoomFactor, double xOffset, double yOffset)

public CropTransformation(double zoomFactor, double xOffset, double yOffset, double cropWidthRatio, double cropHeightRatio)
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_CropTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_CropTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_CropTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_CropTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_CropTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_CropTransformation.png)

## FlipTransformation

```C#
public FlipTransformation(FlipType flipType)

public enum FlipType
{
	Horizontal,
	Vertical
}
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_FlipTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_FlipTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_FlipTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_FlipTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_FlipTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_FlipTransformation.png)

## GrayscaleTransformation

```C#
public GrayscaleTransformation()
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_GrayscaleTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_GrayscaleTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_GrayscaleTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_GrayscaleTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_GrayscaleTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_GrayscaleTransformation.png)

## RotateTransformation

```C#
public RotateTransformation(double degrees) : this(degrees, false, false)

public RotateTransformation(double degrees, bool ccw) : this(degrees, ccw, false)

public RotateTransformation(double degrees, bool ccw, bool resize)

```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_RotateTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_RotateTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_RotateTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_RotateTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_RotateTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_RotateTransformation.png)

## RoundedTransformation

```C#
public RoundedTransformation(double radius

public RoundedTransformation(double radius, double cropWidthRatio, double cropHeightRatio)

public RoundedTransformation(double radius, double cropWidthRatio, double cropHeightRatio, double borderSize, string borderHexColor)
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_RoundedTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_RoundedTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_RoundedTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_RoundedTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_RoundedTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_RoundedTransformation.png)

## SepiaTransformation

```C#
public SepiaTransformation()
```

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_SepiaTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_SepiaTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_SepiaTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_SepiaTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_SepiaTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Windows_SepiaTransformation.png)

```C#
public TintTransformation()
```

NOTE: It's advised to use it with `EnableSolidColor` property set to `true` (it changes transformations behaviour entirely, probably more desired one).

[![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_TintTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/Android_TintTransformation.png) [![](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_TintTransformation_Thumb.jpg)](https://raw.githubusercontent.com/molinch/FFImageLoading/master/samples/Screenshots/Transformations/iOS_TintTransformation.png) [![]