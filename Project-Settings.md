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

<br><br>
[**NEXT &nbsp;→**](Project Settings)