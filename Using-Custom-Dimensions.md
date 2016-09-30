GameAnalytics support the use of 3 custom dimensions.

* Custom01
* Custom02
* Custom03

During the game it is possible to set the **active** value for each custom dimension dynamically. Once a dimension is set it will be **persisted** across sessions/game-start and automatically be added to these event categories.
* Business
* Resource
* Progression

Setting each custom dimension.
``` lua
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.setCustomDimension01("ninja");
gameanalytics.setCustomDimension02("dolphin");
gameanalytics.setCustomDimension03("horde");
```



<br>
> :information_source: <br>
> Read more about custom dimensions [here](http://www.gameanalytics.com/docs/custom-dimensions).


<br><br>
[**NEXT &nbsp;→**](User Information)