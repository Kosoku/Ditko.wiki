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

***

[UIBarButtonItem+KDIExtensions.h](https://github.com/Kosoku/Ditko/blob/master/Ditko/iOS/UIBarButtonItem%2BKDIExtensions.h)

Convenience constructors and block based extensions to replace the usual target/action pattern. The constructors that take a `KDIUIBarButtonItemBlock` parameter will set the `KDI_block` property of the returned `UIBarButtonItem`.

```objc
UIBarButtonItem *item = [UIBarButtonItem KDI_barButtonItemWithTitle:@"Action!" style:UIBarButtonItemStyleDone block:^(__kindof UIBarButtonItem *barButtonItem){
    // take action when the bar button item is tapped!
}];
```

***

[UIControl+KDIExtensions.h](https://github.com/Kosoku/Ditko/blob/master/Ditko/iOS/UIControl%2BKDIExtensions.h)

Block based extensions for `UIControl` to replace the usual target/action pattern. The invoked block passes back the receiver and the `UIControlEvents` that triggered the block. When this is used on `tvOS`, if you pass `UIControlEventTouchUpInside` for the *controlEvents* parameter, it will automatically replace it with `UIControlEventPrimaryActionTriggered`.

```objc
UIButton *button = [UIButton buttonWithType:UIButtonTypeSystem];

[button setTitle:@"Action!" forState:UIControlStateNormal];
[button KDI_addBlock:^(__kindof UIControl *control, UIControlEvents controlEvents){
    // do something when the button is tapped
} forControlEvents:UIControlEventTouchUpInside];
```

***

[NSControl+KDIExtensions.h](https://github.com/Kosoku/Ditko/blob/master/Ditko/macOS/NSControl%2BKDIExtensions.h)

Block based extensions to replace the usual target/action pattern.

```objc
NSButton *button = [NSButton KDI_buttonWithTitle:@"Action!" bezelStyle:NSBezelStyleRounded];

[button setKDI_block:^(__kindof NSControl *control){
    // do something when the button is clicked
}];
```