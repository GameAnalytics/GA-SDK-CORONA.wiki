### Overview

Add new business event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

Business events are used to track in-app purchases with real money.

> :information_source:  
> Mobile games can be hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.

>:warning: <br>
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation).

Receipt validation in Corona is supported for the following stores.
 - **App Store** (iOS)
 - **Google Play Store** (Android)

### Syntax

	gameanalytics.addBusinessEvent( options )

#### options <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required parameters: 
* **currency** ([String](http://docs.coronalabs.com/api/type/String.html)): currency code in ISO 4217 format, e.g USD
* **itemType** ([String](http://docs.coronalabs.com/api/type/String.html)): the type / category of the item
* **itemId** ([String](http://docs.coronalabs.com/api/type/String.html)): specific item bought 

Optional parameters (for both Android iOS):
* **cartType** ([String](http://docs.coronalabs.com/api/type/String.html)): the game location of the purchase
* **amount** ([Number](http://docs.coronalabs.com/api/type/Number.html)): amount in **cents** 
* **receipt** ([String](http://docs.coronalabs.com/api/type/String.html)):
  * Android:
    * Android IAP receipt, must be base64 string, **signature also required when used, read more [here](https://developer.android.com/google/play/billing/billing_reference.html#getBuyIntent)
  * iOS:
    * App Store receipt, must be base64 string, read more [here](https://developer.apple.com/library/content/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html)

Optional parameters (for Android):
* **signature** ([String](http://docs.coronalabs.com/api/type/String.html)): Android IAP signature, must be base64 string, required when using **receipt** read more [here](https://developer.android.com/google/play/billing/billing_reference.html#getBuyIntent)

Optional parameters (for iOS): 
* **autoFetchReceipt** ([Boolean](http://docs.coronalabs.com/api/type/Boolean.html)): if true auto-fetch receipt


## Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics'

-- Non-validated business event (for both Android and iOS)
gameanalytics.addBusinessEvent {
    currency = "USD",
    amount = 100,
    itemType = "boost",
    itemId = "megaBoost",
    cartType = "shop"
}

-- Validated business event (for Android)
gameanalytics.addBusinessEvent {
    currency = "USD",
    amount = 100,
    itemType = "boost",
    itemId = "megaBoost",
    cartType = "shop",
    receipt = "<your_iap_receipt_goes_here>",
    signature = "<your_iap_signature_goes_here>"
}

-- Validated business event (for iOS)
gameanalytics.addBusinessEvent {
    currency = "USD",
    amount = 100,
    itemType = "boost",
    itemId = "megaBoost",
    cartType = "shop",
    receipt = "<your_iap_receipt_goes_here>"
}

-- Validated business event using auto-fetch receipt (for iOS)
gameanalytics.addBusinessEvent {
    currency = "USD",
    amount = 100,
    itemType = "boost",
    itemId = "megaBoost",
    cartType = "shop",
    autoFetchReceipt = true
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addResourceEvent())