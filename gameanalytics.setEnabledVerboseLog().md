### Overview

Enable verbose info logging of analytics. Will output event JSON data to console.


### Syntax

	gameanalytics.setEnabledVerboseLog( flag )

#### flag <sup>(required)</sup>
_[Boolean](http://docs.coronalabs.com/api/type/Boolean.html)._ Enable or disable verbose info log mode


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setEnabledVerboseLog( true )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setEnabledManualSessionHandling())