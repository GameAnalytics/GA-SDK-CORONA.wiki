### Overview

Set 3rd custom dimension. Must be called after [gameanalytics.configureAvailableCustomDimensions03()](gameanalytics.configureAvailableCustomDimensions03()).


### Syntax

	gameanalytics.setCustomDimension03( dimension )

#### dimension <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._ One of the available dimension values set in [gameanalytics.configureAvailableCustomDimensions03()](gameanalytics.configureAvailableCustomDimensions03()). Will persist cross session. Set to empty to reset.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setCustomDimension03( "horde" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setFacebookId())