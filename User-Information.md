During the game it is possible to set information about your users that will then be annotated to all other events.

* gender
* Facebook ID
* birthyear (age)

> :information_source:<br>
> These user values will persist cross session/game-launch.<br>
> Set them to empty string to reset.

<br>
Set gender.
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setGender("female")
```

Set birthyear.
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setBirthYear(1980)
```

Set Facebook ID.
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.setFacebookId("123456789012345")
```

<br>

Go to [gameanalytics.setGender()](gameanalytics.setGender()), [gameanalytics.setBirthYear()](gameanalytics.setBirthYear()) or [gameanalytics.setFacebookId()](gameanalytics.setFacebookId()) for more information on how to use these functions.


<br><br>
[**NEXT &nbsp;→**](Debugging)