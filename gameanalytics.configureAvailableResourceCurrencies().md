### Overview

Defines the available resource currencies. Must be called before [gameanalytics.initialize()](gameanalytics.initialize()) is called.


### Syntax

    gameanalytics.configureAvailableResourceCurrencies( resourceCurrencies )

#### resourceCurrencies <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ List of available resource currencies. All elements of the table must be strings and non-empty. Table size must maximum be 20 and each string must maximum be of length 64.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureAvailableResourceCurrencies( {"gems", "gold"} )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.configureAvailableResourceItemTypes())