### Overview

Set user birth year.


### Syntax

	gameanalytics.setBirthYear( birthYear )

#### birthYear <sup>(required)</sup>
_[Number](http://docs.coronalabs.com/api/type/Number.html)._  Birth year of user (Persists cross session)


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setBirthYear( 1984 )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.startSession())