## Cloud Configuration Support
There is strategy in `FeatureSwitch.Azure` package that reads value from cloud configuration storage - `CloudConfiguration`.

```csharp
[CloudConfiguration(Key = "ThisIsAzureConfigKey")]
public class ThisFeatureIsInTheSkies : BaseFeature {}
```

You can define or override these keys in App Settings section for your web app:

![](https://v0jmna.bn1304.livefilestore.com/y3pUFkvibH_iStKJAgbuN8r-Lx5z2B2Kr850A1dCo9-K1oOK-GXmuHZZ18AU0Y6KdGqI4acCXl0wnKn_l765vk4MLY2isvfL6agchYksE2A0iyeO_RICtKuSLx7LltYrcHXmGS_XvcxOh8WHndlQQGYi4J8yyop5fYsmi-xmXqcT5g/cloud-feature.png)
