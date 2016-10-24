### Overview

Set user facebook id.


### Syntax

	gameanalytics.setFacebookId( facebookId )

#### facebookId <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._  Facebook id of user (Persists cross session).


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setFacebookId( "my_facebook_id" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setGender())