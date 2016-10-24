### Overview

Sets the app build version. Must be called before [gameanalytics.initialize()](gameanalytics.initialize()) is called.


### Syntax

    gameanalytics.configureBuild( build )

#### build <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._ The app build version. Must be non-empty.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureBuild( "0.1.0" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.configureUserId())