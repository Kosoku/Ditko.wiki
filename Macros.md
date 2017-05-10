[KDIColorMacros.h](https://github.com/Kosoku/Ditko/blob/master/Ditko/KDIColorMacros.h)

Macros that expand to appropriate `UIColor` or `NSColor` methods. For example, `KDIColorW(0.5)` expands to `[UIColor colorWithWhite:0.5 alpha:1.0]` on `iOS` platforms and `[NSColor colorWithCalibratedWhite:0.5 alpha:1.0]` on `macOS`.