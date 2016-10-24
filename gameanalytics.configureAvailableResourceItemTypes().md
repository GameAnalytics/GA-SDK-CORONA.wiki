### Overview

Defines the available resource item types. Must be called before [gameanalytics.initialize()](gameanalytics.initialize()) is called.


### Syntax

    gameanalytics.configureAvailableResourceItemTypes( resourceItemTypes )

#### resourceCurrencies <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ List of available resource item types. All elements of the table must be strings and non-empty. Table size must maximum be 20 and each string must maximum be of length 32.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureAvailableResourceItemTypes( {"boost", "lives"} )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.configureBuild())