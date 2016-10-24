### Overview

Set 2nd custom dimension. Must be called after [gameanalytics.configureAvailableCustomDimensions02()](gameanalytics.configureAvailableCustomDimensions02()).


### Syntax

	gameanalytics.setCustomDimension02( dimension )

#### dimension <small>(required)</small>
_[String](http://docs.coronalabs.com/api/type/String.html)._ One of the available dimension values set in [gameanalytics.configureAvailableCustomDimensions02()](gameanalytics.configureAvailableCustomDimensions02()). Will persist cross session. Set to empty to reset.


## Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setCustomDimension02( "dolphin" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setCustomDimension03())