## gameanalytics.configureAvailableResourceCurrencies()

### Overview

Defines the available resource currencies. Must be called before [gameanalytics.initialize()](initialize.markdown) is called.


### Syntax

    gameanalytics.configureAvailableResourceCurrencies( resourceCurrencies )

#### resourceCurrencies <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ List of available resource currencies. All elements of the table must be strings and non-empty. Table size must maximum be 20 and each string must maximum be of length 64.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.configureAvailableResourceCurrencies( {"gems", "gold"} )
``````

<br><br>
[**NEXT &nbsp;→**](configureAvailableResourceItemTypes)