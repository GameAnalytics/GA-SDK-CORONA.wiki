### Overview

Set 1st custom dimension. Must be called after [gameanalytics.configureAvailableCustomDimensions01()](gameanalytics.configureAvailableCustomDimensions01()).


### Syntax

	gameanalytics.setCustomDimension01( dimension )

#### dimension <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._ One of the available dimension values set in [gameanalytics.configureAvailableCustomDimensions01()](gameanalytics.configureAvailableCustomDimensions01()). Will persist cross session. Set to empty to reset.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setCustomDimension01( "ninja" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setCustomDimension02())