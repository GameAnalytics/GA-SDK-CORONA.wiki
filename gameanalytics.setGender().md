### Overview

Set user gender.


### Syntax

	gameanalytics.setGender( gender )

#### gender <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._  Gender of user (Persists cross session). Must be one of 'Male' or 'Female'


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setGender( "Male" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setBirthYear())