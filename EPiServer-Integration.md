## Overview
Using [FeatureSwitch](https://github.com/valdisiljuconoks/FeatureSwitch/wiki) library it's really easy to define feature that is enabled or disabled depending on environment, context or external circumstances.
FeatureSwitch EPiServer integration library provides an easy way to integration UI Control Panel into [EPiServer CMS](http://www.episerver.com) platform for enabling or disabling particular feature on demand.

## Setup
No special setup is needed in order to integrate FeatureSwitch EPiServer library it's done automatically by `InitializableModule` ([code](https://github.com/valdisiljuconoks/FeatureSwitch/blob/master/FeatureSwitch.EPiServer/FeatureSwitchInit.cs))

## Control Panel
Control panel link is registered using `GuiPlugin` attribute from EPiServer library.
![](https://v0jmna.dm2301.livefilestore.com/y2pJ9HQAY7ZQLtpTW3n5WIJ64c5Z3-fvXYPbcZmbBG6sqpdp2CHsL9_TsRB08ZxY8eUPsIdqC_SSvahBxqcGnIt6NSGYTrsEDrt76yT_xvZU6c/epi-home.png?psid=1)

Control Panel looks the same as mentioned in [Asp.Net Mvc integration library](https://github.com/valdisiljuconoks/FeatureSwitch/wiki/Asp.Net-MVC-Integration).
![](https://v0jmna.dm2301.livefilestore.com/y2pIYxarzkEZtw7zHql6cquBQ2D5WdHD49d8mMlPqwQNTTUErcagCgHJi-0QsdIBQCL6bCtVpASuFabr46BfRSmiwA7x_oDeYTIqfgnFsjD4G4/epi-panel.png?psid=1)

## Security
Currently UI Control Panel is mapped to `~/modules/FeatureSwitch` route. By default following roles will have access to this route:
+ Administrators
+ CmsAdmins
+ WebAdmins

Currently if you are using `InitializableModule` there is no easy way to customize this other than registering route and securing location by yourself (copy code from `FeatureSwitchInit.cs`).

## EPiServer Related Strategies
These are few strategies that are defined in EPiServer package and are mainly used in EPiServer context:
* `EPiServerDatabase` - used if feature state is stored in [EPiServer Dynamic Data Store](http://world.episerver.com/documentation/Items/Developers-Guide/EPiServer-CMS/8/Dynamic-data-store/Dynamic-Data-Store/) storage
* `EPiServerSite` - if feature state is dependent on the EPiServer site in which current request is made.

## More Information
[More information](https://github.com/valdisiljuconoks/FeatureSwitch/wiki/Extending-FeatureSwitch-library) about extending FeatureSwitch library.