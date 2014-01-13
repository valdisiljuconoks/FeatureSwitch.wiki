## Feature toggling framework for various types of applications
Have you ever wrote the code like following to verify that either you have to disable or enable some functionality base on set of conditions (usually different sources):

```
  if(ConfigurationManager.AppSettings["MyKey"] == "true")
      return ...;
```

or something like this:

```
  if(HttpContext.Current != null && HttpContext.Current.Session != null && HttpContext.Current.Session["MyKey"] == "true")
      return ...;
```

FeatureSwitch library should reduce amount of time and code needed to implement feature toggle in unified way.
FeatureSwitch library is easily adoptable and extendable.

## Overview
FeatureSwitch library is based on two basic aspects [features](https://github.com/valdisiljuconoks/FeatureSwitch/wiki#features) and [strategies](https://github.com/valdisiljuconoks/FeatureSwitch/wiki#strategies). In combination they provide enough input data for feature set builder to construct feature context to be used later to check whether particular feature is enabled or disabled.

## Features
Feature is main aspect of FeatureSwitch library it's your logical feature representation - either it's enabled or disabled. You will need to define your features to work with FeatureSwitch library.
To define your feature you have to create class that inherits from `FeatureSwitch.BaseFeature` class:

```
  public class MySampleFeature : FeatureSwitch.BaseFeature
  {
  }
```

Keep in mind that you will need to add at least one [strategy](https://github.com/valdisiljuconoks/FeatureSwitch/wiki#strategies) for the feature in order to enable it.
By default every feature is **disabled**.


## Setup (FeatureSet builder)
To get started with FeatureSwitch you need to kick-off [FeatureSetBuilder](https://github.com/valdisiljuconoks/FeatureSwitch/blob/master/FeatureSwitch/FeatureSetBuilder.cs) by calling `Build()` instance method:

```
  var builder = new FeatureSetBuilder();
  builder.Build();
```

By calling `Build` method you are triggering auto-discovery of features in current application domain loaded assemblies. Auto-discovery will look for classes inheriting from `FeatureSwitch.BaseFeature` class. Those are assumed to be features. After features have been discovered and set has been built you are able to check whether feature is enabled or not:

```
  var isEnabled = FeatureContext.IsEnabled<MySampleFeature>();
```

## Strategies

## More information
