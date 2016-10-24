### Overview

Add new resource event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

Resources events are used to track your in-game economy. From setting up the event you will be able to see three types of events in the tool. Flow, the total balance from currency spent and rewarded. Sink is all currency spent on items, and lastly source, being all currency rewarded in game.


### Syntax

	gameanalytics.addResourceEvent( options )

#### options <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required paramaters: 
* **flowType** ([String](http://docs.coronalabs.com/api/type/String.html)): Add ('Source') or substract ('Sink') resource, value must be 'Source' or 'Sink'
* **currency** ([String](http://docs.coronalabs.com/api/type/String.html)): one of the available resource currencies 
* **amount** ([Number](http://docs.coronalabs.com/api/type/Number.html)): amount sourced or sinked, must be greater than zero 
* **itemType** ([String](http://docs.coronalabs.com/api/type/String.html)): one of the available item types 
* **itemId** ([String](http://docs.coronalabs.com/api/type/String.html)): item id, max length=32


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addResourceEvent {
    flowType = "Sink",
    currency = "gold",
    amount = 10,
    itemType = "lives",
    itemId = "5lives"
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addProgressionEvent())