### Using CocoaPods

The easiest way to integrate MagicalRecord in your project is to use [CocoaPods](http://cocoapods.org/) and add the [MagicalRecord pod](https://github.com/CocoaPods/Specs/tree/master/MagicalRecord) by simply adding `pod "MagicalRecord"` into your `Podfile`.

### Manually

If you don't want to use CocoaPods, you may alternatively add MagicalRecord to your project manually instead:

1. Add MagicalRecord as a git submodule
 * `cd basefolder`   <where .git is>
 * `git submodule add https://github.com/magicalpanda/MagicalRecord.git myApp/vendor/MagicalRecord`
 * `git commit -m "Adding MagicalRecord submodule"`

2. Add MagicalRecord to the App in Xcode
 * File -> Add files to "myApp"...
 * Navigate to `myApp/vendor/MagicalRecord/MagicalRecord`
 * Uncheck "Copy items into destination group's folder"


### Additional

 If you'll be using the shorthand notation, make sure to add `pod "MagicalRecord/Shorthand"` into your `Podfile` instead. After that, just add:

```objective-c
#ifdef __OBJC__
  ....
  #define MR_SHORTHAND
  #import <CoreData+MagicalRecord.h>
#endif
```
To your `.pch` file.