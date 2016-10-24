### Overview

Defines the available dimensions for custom dimension 2. Must be called before [gameanalytics.initialize()](gameanalytics.initialize()) is called.


### Syntax

    gameanalytics.configureAvailableCustomDimensions02( dimensions )

#### dimensions <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ List of available dimensions of custom dimension 2. All elements of the table must be strings and non-empty. Table size must maximum be 20 and each string must maximum be of length 32.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureAvailableCustomDimensions02( {"whale", "dolphin"} )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.configureAvailableCustomDimensions03())