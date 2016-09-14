FeatureSwitch library got yet another plugin in its family. [Glimpse](http://getglimpse.com/) is an amazing framework for troubleshooting and tracing your web application, even in production environment. If by coincidence you are a consumer of this framework and also use FeatureSwitch library, then now they run together. You can access your features through Glimpse control panel.

You need to install a package from nuget.org feed:

```
Install-Package FeatureSwitch.Glimpse
```

Using `FeatureSwitch.Glimpse` package you can get an overview of your features and its state through `FeatureSwitch` tab.

![](https://v0jmna.bn1304.livefilestore.com/y3prp9fv4fTq4f04NyOr2Iv0zzwenQtbkrsrSRpAkC3TptJiKQCwIX2i00_dTaQxqnGy_jMYXLOI4vB1B4-bOSfVUdbeRxvaMwyC_JqO8J2Ybx1kuZM5bUoKaXPM8rLQ72Xr4qOLIgWGLBb6uzc6AqrPb5ciUSGkpvxY8PBzkvMSXc/feature.switch-glimpse.png?psid=1)

There is also an Glimpse's `resource` which provides you an access to FeatureSwitch control panel. You can enable/disable particular feature.

![](http://blog.tech-fellow.net/content/images/2015/06/glimpse-2.png)

If check-box for the feature is disabled in Glimpse control panel it means that there are only read-only strategies configured for feature.

## Fix for incorrect feature state

There could be a case when incorrect feature state is shown in Glimpse's resource `FeatureSwitch Config`. If you your feature has strategy based on `HttpSession` then there is a high chance that state for the feature will be incorrect. This is due to the fact that Glimpse `HttpHandler` is not session state enabled. While executing Glimpse resource Session is set to null which means that FeatureSwitch context detects this feature as disabled.
If you need correct state this is easy to fix. Find following line in `web.config` file:

```
<system.webServer>
  <handlers>
    <add name="Glimpse" path="glimpse.axd" verb="GET" type="Glimpse.AspNet.HttpHandler, Glimpse.AspNet" preCondition="integratedMode" />
  </handlers>
</system.webServer>
```

This controls what is invoked when accessing Glimpse. You need to change Glimpse's default `HttpHandler` to FeatureSwitch custom one:

```
<system.webServer>
  <handlers>
    <add name="Glimpse" path="glimpse.axd" verb="GET" type="FeatureSwitch.Glimpse.SessionHttpHandler, FeatureSwitch.Glimpse" preCondition="integratedMode" />
  </handlers>
</system.webServer>
```

Now correct state should show up in FeatureSwitch control panel as `HttpSession` is now available for Glimpse's resources.