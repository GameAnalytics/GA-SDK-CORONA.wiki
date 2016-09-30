## gameanalytics.initialize()

### Overview

Initializes the GameAnalytics plugin. No configuration calls can be made after this method has been called.


### Syntax

    gameanalytics.initialize( options )

#### options <small>(required)</small>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required paramaters: 
* **gameKey** (game key of your game, [String](http://docs.coronalabs.com/api/type/String.html))
* **gameSecret** (secret key of your game, [String](http://docs.coronalabs.com/api/type/String.html)) 

Both keys can be found by logging into your GameAnalytics account [here](https://go.gameanalytics.com/login).


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.initialize {
	gameKey = "<your_game_key_goes_here>",
	gameSecret = "<your_secret_key_goes_here>"
}
``````

<br><br>
[**NEXT &nbsp;→**](addBusinessEvent)