### Overview

Start a new session.

* if sdk is initialized
* if manual session handling is enabled

If a current session is currently active then it will end this session and start a new.

### Syntax

	gameanalytics.startSession()


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.startSession()
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.endSession())