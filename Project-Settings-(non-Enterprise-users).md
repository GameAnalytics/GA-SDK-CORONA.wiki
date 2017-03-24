To use this plugin for **non-Enterprise** users, add an entry into the **plugins** table of **build.settings**. When added, the build server will integrate the plugin during the build phase. For Enterprise users please read instructions below.

``````
settings =
{
    plugins =
    {
        ["plugin.gameanalytics_v2"] =
        {
            publisherId = "com.gameanalytics",
            supportedPlatforms = { iphone=true, android=true }
        },
    },      
}
``````

> :information_source:
> For Android, the following permissions/features are automatically added when using this plugin:
``````
android =
{
    usesPermissions =
    {
        "android.permission.INTERNET",
        "android.permission.ACCESS_NETWORK_STATE"
    },
},
``````

## Enterprise users
Enterprise users need to download the latest package directly from our servers. Unzip the file and use include the libraries for each platform (iOS or Android).    

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](http://download.gameanalytics.com/corona/plugin.gameanalytics_v2.zip) 

&nbsp;

[**NEXT &nbsp;→**](Configuration)