To use this plugin, add an entry into the **plugins** table of **build.settings**. When added, the build server will integrate the plugin during the build phase.

``````
settings =
{
    plugins =
    {
        ["plugin.gameanalytics"] =
        {
            publisherId = "com.gameanalytics",
            supportedPlatforms = { iphone=true, android=true }
        },
    },      
}
``````

> :information_source:<br>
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

<br><br>
[**NEXT &nbsp;→**](Available Functions)