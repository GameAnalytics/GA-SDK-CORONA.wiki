## gameanalytics.configureUserId()

### Overview

Set a custom unique user_id identifying the user. Must be called before [gameanalytics.initialize()](initialize) is called.


### Syntax

    gameanalytics.configureUserId( id )

##### build <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._ The custom id. Must be non-empty.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.configureUserId( "my_custom_id" )
``````

<br><br>
[**NEXT &nbsp;→**](initialize)