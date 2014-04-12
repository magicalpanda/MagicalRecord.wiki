MagicalRecord 2.3 is a point release update, so we've done our best to make sure it's still compatible with the same methods you were using under earlier releases. There are, however, a few places where things needed to change to support upcoming features in MagicalRecord 3.0, or to fix bugs that couldn't be fixed in other ways.

With a couple of noted exceptions, your app should still build and run under MagicalRecord 2.3 if you were running version 2.2.

## Logging

We've replaced our logging with code that's configurable at runtime, rather than requiring project configuration changes. There are more details in our [Logging Guide](wiki/Logging).

### Deprecated methods

For the most part, you should just be able to build your app with MagicalRecord 2.3 and Xcode will point out any places you need update your methods to non-deprecated alternatives (it'll even tell you _what_ to replace it with!).

### MR_entityName is now MR_nameOfEntity

In earlier releases of MagicalRecord, we provided `+ MR_entityName` to retrieve the name of an entity from it's class:

```objc
NSString *personEntityName = [PersonEntity MR_entityName];
```

This method called through to `+ entityName` on your entity subclasses and returned the value of that method if it was available. If not, it returned the name of the entity's subclass. 

Unfortunately, `entityName` is declared on NSObject as a private method by Apple so when you tried to submit your app to either of the App Stores a validation warning was shown. No apps have been rejected, but we thought it best to be proactive and solve this.

As of MagicalRecord 2.3, `MR_entityName` is deprecated and you should use `MR_nameOfEntity`. The older method will be removed in MagicalRecord 3.0. 

We're coordinating with the mogenerator team to update the default templates so that the new `nameOfEntity` method is part of their default templates, but to update you need to do two things:

1. Search through your entity subclasses for `+ (NSString *)entityName` and replace them with `+ (NSString *)nameOfEntity`;
2. Build your project and look through the warnings for the deprecation notices — they'll tell you where you need to replace `MR_entityName` with `MR_nameOfEntity`.

> **NOTE:** If you've been using `MR_SHORTHAND` to use the shorter methods, we no longer provide a shorthand version of this method. You should replace all instances calling the `entityName` method with `nameOfEntity`.