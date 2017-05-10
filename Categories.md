[UIColor+KDIExtensions.h](https://github.com/Kosoku/Ditko/blob/master/Ditko/iOS/UIColor%2BKDIExtensions.h) and [NSColor+KDIExtensions.h](https://github.com/Kosoku/Ditko/blob/master/Ditko/macOS/NSColor%2BKDIExtensions.h)

Various color related methods. Get a random opaque RGB color with `KDI_colorRandomRGB` or add alpha with `KDI_colorRandomRGBA`.

`KDI_contrastingColor` will return either black or white depending is which is perceived as more readable when placed on top the receiver. It computes the perceived brightness using the [https://www.w3.org/TR/AERT#color-contrast](https://www.w3.org/TR/AERT#color-contrast) formula.

`KDI_inverseColor` will return the inverse of the receiver where the inverse of black is white.

`KDI_colorWithHexadecimalString:` will return a color created from the provided string, which can be upper or lowercase and optionally include the # mark.

```objc
UIColor *white = [UIColor KDI_colorWithHexadecimalString:@"#ffff"];

// or use the convenience macro

white = KDIColorHexadecimal(@"ffff");
```