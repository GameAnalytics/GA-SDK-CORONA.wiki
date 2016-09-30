Before you can send events you have to call [gameanalytics.initialize()](gameanalytics.initialize()).

###With activity
Since version **2.1.0** of the SDK we recommend that you call this function to initialize, using the apps **main activity**, and the **game key** and **game secret** for your game. 

``` lua
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.initialize {
    gameKey = "<your_game_key_goes_here>",
    gameSecret = "<your_secret_key_goes_here>"
}
``` 

<br>

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
## Session
Once [gameanalytics.initialize()](gameanalytics.initialize()) is called it will **start the first session** and automatically handle session changes based on activity events. Read more about sessions [here](Session Handling) including **manual session handling**.

<br>
##Example
Below is a common example of the code placed in the main activity class.

``` lua 
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.setEnabledInfoLog(true)
gameanalytics.setEnabledVerboseLog(true)

-- Configure available virtual currencies and item types
gameanalytics.configureAvailableResourceCurrencies({"gems", "gold"})
gameanalytics.configureAvailableResourceItemTypes({"boost", "lives"})

-- Configure available custom dimensions
gameanalytics.configureAvailableCustomDimensions01({"ninja", "samurai"})
gameanalytics.configureAvailableCustomDimensions02({"whale", "dolphin"})
gameanalytics.configureAvailableCustomDimensions03({"horde", "alliance"});

-- Configure build version
gameanalytics.configureBuild("0.1.0");

-- Initialize
gameanalytics.initializeWithGameKey {
    gameKey = "[game key]", 
    gameSecret = "[secret key]")
}
```

<br><br>
[**NEXT &nbsp;→**](About Events)