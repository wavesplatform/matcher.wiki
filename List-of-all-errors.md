## List of entities

| # | Code | Name |
|--:|-----:|:-----|
| 1 | 0 | common |
| 2 | 1 | request |
| 3 | 2 | feature |
| 4 | 3 | account |
| 5 | 4 | address |
| 6 | 5 | exchangeTx |
| 7 | 6 | balance |
| 8 | 7 | script |
| 9 | 8 | orderBook |
| 10 | 9 | order |
| 11 | 10 | version |
| 12 | 11 | asset |
| 13 | 12 | pubKey |
| 14 | 13 | signature |
| 15 | 14 | assetPair |
| 16 | 15 | amount |
| 17 | 16 | price |
| 18 | 17 | fee |
| 19 | 18 | expiration |
| 20 | 100 | producer |

## List of error classes

| # | Code | Name |
|--:|-----:|:-----|
| 1 | 0 | common |
| 2 | 1 | broken |
| 3 | 2 | denied |
| 4 | 3 | unsupported |
| 5 | 4 | unexpected |
| 6 | 5 | blacklisted |
| 7 | 6 | notEnough |
| 8 | 7 | limitReached |
| 9 | 8 | duplicate |
| 10 | 9 | notFound |
| 11 | 10 | canceled |
| 12 | 11 | immutable |
| 13 | 12 | timedOut |
| 14 | 13 | starting |
| 15 | 14 | stopping |
| 16 | 15 | outOfBound |
| 17 | 16 | disabled |


## List of errors

| # | Code | Object | Part | Class| Name |
|--:|-----:|:-------|:-----|:-----|:-----|
| 1 | 13 | common | common | starting | [MatcherIsStarting](#error-MatcherIsStarting) |
| 2 | 14 | common | common | stopping | [MatcherIsStopping](#error-MatcherIsStopping) |
| 3 | 515 | common | feature | unsupported | [FeatureNotImplemented](#error-FeatureNotImplemented) |
| 4 | 528 | common | feature | disabled | [FeatureDisabled](#error-FeatureDisabled) |
| 5 | 3076 | common | pubKey | unexpected | [UnexpectedMatcherPublicKey](#error-UnexpectedMatcherPublicKey) |
| 6 | 25601 | common | producer | broken | [CanNotPersistEvent](#error-CanNotPersistEvent) |
| 7 | 1048580 | request | common | unexpected | [CancelRequestIsIncomplete](#error-CancelRequestIsIncomplete) |
| 8 | 1051904 | request | signature | common | [RequestInvalidSignature](#error-RequestInvalidSignature) |
| 9 | 2097923 | feature | account | unsupported | [AccountFeatureUnsupported](#error-AccountFeatureUnsupported) |
| 10 | 2099459 | feature | order | unsupported | [OrderVersionUnsupported](#error-OrderVersionUnsupported) |
| 11 | 2099971 | feature | asset | unsupported | [AssetFeatureUnsupported](#error-AssetFeatureUnsupported) |
| 12 | 3145733 | account | common | blacklisted | [AddressIsBlacklisted](#error-AddressIsBlacklisted) |
| 13 | 3147270 | account | balance | notEnough | [BalanceNotEnough](#error-BalanceNotEnough) |
| 14 | 3147520 | account | script | common | [AccountScriptReturnedError](#error-AccountScriptReturnedError) |
| 15 | 3147521 | account | script | broken | [AccountScriptException](#error-AccountScriptException) |
| 16 | 3147522 | account | script | denied | [AccountScriptDeniedOrder](#error-AccountScriptDeniedOrder) |
| 17 | 3147524 | account | script | unexpected | [AccountScriptUnexpectResult](#error-AccountScriptUnexpectResult) |
| 18 | 3148035 | account | order | unsupported | [AccountNotSupportOrderVersion](#error-AccountNotSupportOrderVersion) |
| 19 | 3148039 | account | order | limitReached | [ActiveOrdersLimitReached](#error-ActiveOrdersLimitReached) |
| 20 | 3148040 | account | order | duplicate | [OrderDuplicate](#error-OrderDuplicate) |
| 21 | 5245184 | exchangeTx | order | common | [CanNotCreateExchangeTransaction](#error-CanNotCreateExchangeTransaction) |
| 22 | 8388609 | orderBook | common | broken | [OrderBookBroken](#error-OrderBookBroken) |
| 23 | 8388612 | orderBook | common | unexpected | [OrderBookUnexpectedState](#error-OrderBookUnexpectedState) |
| 24 | 8388624 | orderBook | common | disabled | [OrderBookStopped](#error-OrderBookStopped) |
| 25 | 9437184 | order | common | common | [OrderCommonValidationFailed](#error-OrderCommonValidationFailed) |
| 26 | 9437191 | order | common | limitReached | [OrderFull](#error-OrderFull) |
| 27 | 9437193 | order | common | notFound | [OrderNotFound](#error-OrderNotFound) |
| 28 | 9437194 | order | common | canceled | [OrderCanceled](#error-OrderCanceled) |
| 29 | 9437195 | order | common | immutable | [OrderFinalized](#error-OrderFinalized) |
| 30 | 9439746 | order | version | denied | [OrderVersionIsNotAllowed](#error-OrderVersionIsNotAllowed) |
| 31 | 9439747 | order | version | unsupported | [UnsupportedOrderVersion](#error-UnsupportedOrderVersion) |
| 32 | 9440260 | order | pubKey | unexpected | [UnexpectedSender](#error-UnexpectedSender) |
| 33 | 9440512 | order | signature | common | [OrderInvalidSignature](#error-OrderInvalidSignature) |
| 34 | 9440770 | order | assetPair | denied | [AssetPairIsNotAllowed](#error-AssetPairIsNotAllowed) |
| 35 | 9440771 | order | assetPair | unsupported | [OrderAssetPairReversed](#error-OrderAssetPairReversed) |
| 36 | 9440776 | order | assetPair | duplicate | [AssetPairSameAssets](#error-AssetPairSameAssets) |
| 37 | 9441026 | order | amount | denied | [OrderInvalidAmount](#error-OrderInvalidAmount) |
| 38 | 9441282 | order | price | denied | [OrderInvalidPrice](#error-OrderInvalidPrice) |
| 39 | 9441284 | order | price | unexpected | [PriceLastDecimalsMustBeZero](#error-PriceLastDecimalsMustBeZero) |
| 40 | 9441295 | order | price | outOfBound | [DeviantOrderPrice](#error-DeviantOrderPrice) |
| 41 | 9441540 | order | fee | unexpected | [UnexpectedFeeAsset](#error-UnexpectedFeeAsset) |
| 42 | 9441542 | order | fee | notEnough | [FeeNotEnough](#error-FeeNotEnough) |
| 43 | 9441551 | order | fee | outOfBound | [DeviantOrderMatcherFee](#error-DeviantOrderMatcherFee) |
| 44 | 9441798 | order | expiration | notEnough | [WrongExpiration](#error-WrongExpiration) |
| 45 | 11534337 | asset | common | broken | [InvalidAsset](#error-InvalidAsset) |
| 46 | 11534341 | asset | common | blacklisted | [AssetBlacklisted](#error-AssetBlacklisted) |
| 47 | 11534345 | asset | common | notFound | [AssetNotFound](#error-AssetNotFound) |
| 48 | 11536128 | asset | script | common | [AssetScriptReturnedError](#error-AssetScriptReturnedError) |
| 49 | 11536129 | asset | script | broken | [AssetScriptException](#error-AssetScriptException) |
| 50 | 11536130 | asset | script | denied | [AssetScriptDeniedOrder](#error-AssetScriptDeniedOrder) |
| 51 | 11536132 | asset | script | unexpected | [AssetScriptUnexpectResult](#error-AssetScriptUnexpectResult) |
| 52 | 11538181 | asset | amount | blacklisted | [AmountAssetBlacklisted](#error-AmountAssetBlacklisted) |
| 53 | 11538437 | asset | price | blacklisted | [PriceAssetBlacklisted](#error-PriceAssetBlacklisted) |
| 54 | 11538693 | asset | fee | blacklisted | [FeeAssetBlacklisted](#error-FeeAssetBlacklisted) |

## Detailed errors

### Common errors

<a id="error-MatcherIsStarting"></a>
#### MatcherIsStarting

* Code: 13
* Object: _common_ == 0 == `13 >> 20 & 0xFFF`
* Part: _common_ == 0 == `13 >> 8 & 0xFFF`
* Class: _starting_ == 13 == `13 & 0xFF`

##### Sample

```json
{
  "template" : "System is starting",
  "error" : 13,
  "message" : "System is starting"
}
```

<a id="error-MatcherIsStopping"></a>
#### MatcherIsStopping

* Code: 14
* Object: _common_ == 0 == `14 >> 20 & 0xFFF`
* Part: _common_ == 0 == `14 >> 8 & 0xFFF`
* Class: _stopping_ == 14 == `14 & 0xFF`

##### Sample

```json
{
  "template" : "System is shutting down",
  "error" : 14,
  "message" : "System is shutting down"
}
```

<a id="error-FeatureNotImplemented"></a>
#### FeatureNotImplemented

* Code: 515
* Object: _common_ == 0 == `515 >> 20 & 0xFFF`
* Part: _feature_ == 2 == `515 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `515 & 0xFF`

##### Sample

```json
{
  "template" : "This feature is not implemented",
  "error" : 515,
  "message" : "This feature is not implemented"
}
```

<a id="error-FeatureDisabled"></a>
#### FeatureDisabled

* Code: 528
* Object: _common_ == 0 == `528 >> 20 & 0xFFF`
* Part: _feature_ == 2 == `528 >> 8 & 0xFFF`
* Class: _disabled_ == 16 == `528 & 0xFF`

##### Sample

```json
{
  "template" : "This feature is disabled, contact with the administrator",
  "error" : 528,
  "message" : "This feature is disabled, contact with the administrator"
}
```

<a id="error-UnexpectedMatcherPublicKey"></a>
#### UnexpectedMatcherPublicKey

* Code: 3076
* Object: _common_ == 0 == `3076 >> 20 & 0xFFF`
* Part: _pubKey_ == 12 == `3076 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `3076 & 0xFF`

##### Sample

```json
{
  "template" : "The required matcher public key for this DEX is {{required}}, but given {{given}}",
  "error" : 3076,
  "message" : "The required matcher public key for this DEX is 4jSaBhDPm3, but given 4jSaBhDPm3",
  "params" : {
    "given" : "4jSaBhDPm3",
    "required" : "4jSaBhDPm3"
  }
}
```

<a id="error-CanNotPersistEvent"></a>
#### CanNotPersistEvent

* Code: 25601
* Object: _common_ == 0 == `25601 >> 20 & 0xFFF`
* Part: _producer_ == 100 == `25601 >> 8 & 0xFFF`
* Class: _broken_ == 1 == `25601 & 0xFF`

##### Sample

```json
{
  "template" : "Can not persist event, please retry later or contact with the administrator",
  "error" : 25601,
  "message" : "Can not persist event, please retry later or contact with the administrator"
}
```


### ExchangeTx errors

<a id="error-CanNotCreateExchangeTransaction"></a>
#### CanNotCreateExchangeTransaction

* Code: 5245184
* Object: _exchangeTx_ == 5 == `5245184 >> 20 & 0xFFF`
* Part: _order_ == 9 == `5245184 >> 8 & 0xFFF`
* Class: _common_ == 0 == `5245184 & 0xFF`

##### Sample

```json
{
  "template" : "Can't verify the order by an exchange transaction: {{details}}",
  "error" : 5245184,
  "message" : "Can't verify the order by an exchange transaction: some string",
  "params" : {
    "details" : "some string"
  }
}
```


### Request errors

<a id="error-CancelRequestIsIncomplete"></a>
#### CancelRequestIsIncomplete

* Code: 1048580
* Object: _request_ == 1 == `1048580 >> 20 & 0xFFF`
* Part: _common_ == 0 == `1048580 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `1048580 & 0xFF`

##### Sample

```json
{
  "template" : "Either timestamp or orderId must be specified",
  "error" : 1048580,
  "message" : "Either timestamp or orderId must be specified"
}
```

<a id="error-RequestInvalidSignature"></a>
#### RequestInvalidSignature

* Code: 1051904
* Object: _request_ == 1 == `1051904 >> 20 & 0xFFF`
* Part: _signature_ == 13 == `1051904 >> 8 & 0xFFF`
* Class: _common_ == 0 == `1051904 & 0xFF`

##### Sample

```json
{
  "template" : "The request has an invalid signature",
  "error" : 1051904,
  "message" : "The request has an invalid signature"
}
```


### Order errors

<a id="error-OrderCommonValidationFailed"></a>
#### OrderCommonValidationFailed

* Code: 9437184
* Object: _order_ == 9 == `9437184 >> 20 & 0xFFF`
* Part: _common_ == 0 == `9437184 >> 8 & 0xFFF`
* Class: _common_ == 0 == `9437184 & 0xFF`

##### Sample

```json
{
  "template" : "The order is invalid: {{details}}",
  "error" : 9437184,
  "message" : "The order is invalid: some string",
  "params" : {
    "details" : "some string"
  }
}
```

<a id="error-OrderFull"></a>
#### OrderFull

* Code: 9437191
* Object: _order_ == 9 == `9437191 >> 20 & 0xFFF`
* Part: _common_ == 0 == `9437191 >> 8 & 0xFFF`
* Class: _limitReached_ == 7 == `9437191 & 0xFF`

##### Sample

```json
{
  "template" : "The order {{id}} is filled",
  "error" : 9437191,
  "message" : "The order 4jSaBhDPm3 is filled",
  "params" : {
    "id" : "4jSaBhDPm3"
  }
}
```

<a id="error-OrderNotFound"></a>
#### OrderNotFound

* Code: 9437193
* Object: _order_ == 9 == `9437193 >> 20 & 0xFFF`
* Part: _common_ == 0 == `9437193 >> 8 & 0xFFF`
* Class: _notFound_ == 9 == `9437193 & 0xFF`

##### Sample

```json
{
  "template" : "The order {{id}} not found",
  "error" : 9437193,
  "message" : "The order 4jSaBhDPm3 not found",
  "params" : {
    "id" : "4jSaBhDPm3"
  }
}
```

<a id="error-OrderCanceled"></a>
#### OrderCanceled

* Code: 9437194
* Object: _order_ == 9 == `9437194 >> 20 & 0xFFF`
* Part: _common_ == 0 == `9437194 >> 8 & 0xFFF`
* Class: _canceled_ == 10 == `9437194 & 0xFF`

##### Sample

```json
{
  "template" : "The order {{id}} is canceled",
  "error" : 9437194,
  "message" : "The order 4jSaBhDPm3 is canceled",
  "params" : {
    "id" : "4jSaBhDPm3"
  }
}
```

<a id="error-OrderFinalized"></a>
#### OrderFinalized

* Code: 9437195
* Object: _order_ == 9 == `9437195 >> 20 & 0xFFF`
* Part: _common_ == 0 == `9437195 >> 8 & 0xFFF`
* Class: _immutable_ == 11 == `9437195 & 0xFF`

##### Sample

```json
{
  "template" : "The order {{id}} is finalized",
  "error" : 9437195,
  "message" : "The order 4jSaBhDPm3 is finalized",
  "params" : {
    "id" : "4jSaBhDPm3"
  }
}
```

<a id="error-OrderVersionIsNotAllowed"></a>
#### OrderVersionIsNotAllowed

* Code: 9439746
* Object: _order_ == 9 == `9439746 >> 20 & 0xFFF`
* Part: _version_ == 10 == `9439746 >> 8 & 0xFFF`
* Class: _denied_ == 2 == `9439746 & 0xFF`

##### Sample

```json
{
  "template" : "The orders of version {{version}} are not allowed by matcher. Allowed order versions are: {{allowedOrderVersions}}",
  "error" : 9439746,
  "message" : "The orders of version 1 are not allowed by matcher. Allowed order versions are: {1}",
  "params" : {
    "allowedOrderVersions" : [ 1 ],
    "version" : 1
  }
}
```

<a id="error-UnsupportedOrderVersion"></a>
#### UnsupportedOrderVersion

* Code: 9439747
* Object: _order_ == 9 == `9439747 >> 20 & 0xFFF`
* Part: _version_ == 10 == `9439747 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `9439747 & 0xFF`

##### Sample

```json
{
  "template" : "The orders of version {{version}} is not supported. Supported order versions can be obtained via /matcher/settings GET method",
  "error" : 9439747,
  "message" : "The orders of version 1 is not supported. Supported order versions can be obtained via /matcher/settings GET method",
  "params" : {
    "version" : 1
  }
}
```

<a id="error-UnexpectedSender"></a>
#### UnexpectedSender

* Code: 9440260
* Object: _order_ == 9 == `9440260 >> 20 & 0xFFF`
* Part: _pubKey_ == 12 == `9440260 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `9440260 & 0xFF`

##### Sample

```json
{
  "template" : "The sender {{given}} does not match expected {{required}}",
  "error" : 9440260,
  "message" : "The sender 4h4bzCdkVY does not match expected 4h4bzCdkVY",
  "params" : {
    "given" : "4h4bzCdkVY",
    "required" : "4h4bzCdkVY"
  }
}
```

<a id="error-OrderInvalidSignature"></a>
#### OrderInvalidSignature

* Code: 9440512
* Object: _order_ == 9 == `9440512 >> 20 & 0xFFF`
* Part: _signature_ == 13 == `9440512 >> 8 & 0xFFF`
* Class: _common_ == 0 == `9440512 & 0xFF`

##### Sample

```json
{
  "template" : "The signature of order {{id}} is invalid: {{details}}",
  "error" : 9440512,
  "message" : "The signature of order 4jSaBhDPm3 is invalid: some string",
  "params" : {
    "details" : "some string",
    "id" : "4jSaBhDPm3"
  }
}
```

<a id="error-AssetPairIsNotAllowed"></a>
#### AssetPairIsNotAllowed

* Code: 9440770
* Object: _order_ == 9 == `9440770 >> 20 & 0xFFF`
* Part: _assetPair_ == 14 == `9440770 >> 8 & 0xFFF`
* Class: _denied_ == 2 == `9440770 & 0xFF`

##### Sample

```json
{
  "template" : "Trading is not allowed for the {{assetPair}} asset pair",
  "error" : 9440770,
  "message" : "Trading is not allowed for the BzgirMH-WAVES asset pair",
  "params" : {
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    }
  }
}
```

<a id="error-OrderAssetPairReversed"></a>
#### OrderAssetPairReversed

* Code: 9440771
* Object: _order_ == 9 == `9440771 >> 20 & 0xFFF`
* Part: _assetPair_ == 14 == `9440771 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `9440771 & 0xFF`

##### Sample

```json
{
  "template" : "The {{assetPair}} asset pair should be reversed",
  "error" : 9440771,
  "message" : "The BzgirMH-WAVES asset pair should be reversed",
  "params" : {
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    }
  }
}
```

<a id="error-AssetPairSameAssets"></a>
#### AssetPairSameAssets

* Code: 9440776
* Object: _order_ == 9 == `9440776 >> 20 & 0xFFF`
* Part: _assetPair_ == 14 == `9440776 >> 8 & 0xFFF`
* Class: _duplicate_ == 8 == `9440776 & 0xFF`

##### Sample

```json
{
  "template" : "The amount and price assets must be different, but they are: {{assetId}}",
  "error" : 9440776,
  "message" : "The amount and price assets must be different, but they are: WAVES",
  "params" : {
    "assetId" : "WAVES"
  }
}
```

<a id="error-OrderInvalidAmount"></a>
#### OrderInvalidAmount

* Code: 9441026
* Object: _order_ == 9 == `9441026 >> 20 & 0xFFF`
* Part: _amount_ == 15 == `9441026 >> 8 & 0xFFF`
* Class: _denied_ == 2 == `9441026 & 0xFF`

##### Sample

```json
{
  "template" : "The order's amount {{amount}} {{assetPair}} does not meet matcher requirements: max amount = {{maxAmount}}, min amount = {{minAmount}}, step amount = {{stepAmount}}",
  "error" : 9441026,
  "message" : "The order's amount 0.0005 BzgirMH-WAVES does not meet matcher requirements: max amount = 6, min amount = 6, step amount = 6",
  "params" : {
    "minAmount" : "6",
    "amount" : "0.0005",
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    },
    "stepAmount" : "6",
    "maxAmount" : "6"
  }
}
```

<a id="error-OrderInvalidPrice"></a>
#### OrderInvalidPrice

* Code: 9441282
* Object: _order_ == 9 == `9441282 >> 20 & 0xFFF`
* Part: _price_ == 16 == `9441282 >> 8 & 0xFFF`
* Class: _denied_ == 2 == `9441282 & 0xFF`

##### Sample

```json
{
  "template" : "The order's price {{price}} {{assetPair}} does not meet matcher requirements: max price = {{maxPrice}}, min price = {{minPrice}}, step price = {{stepPrice}}",
  "error" : 9441282,
  "message" : "The order's price 0.00000005 BzgirMH-WAVES does not meet matcher requirements: max price = 6, min price = 6, step price = 6",
  "params" : {
    "price" : "0.00000005",
    "minPrice" : "6",
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    },
    "stepPrice" : "6",
    "maxPrice" : "6"
  }
}
```

<a id="error-PriceLastDecimalsMustBeZero"></a>
#### PriceLastDecimalsMustBeZero

* Code: 9441284
* Object: _order_ == 9 == `9441284 >> 20 & 0xFFF`
* Part: _price_ == 16 == `9441284 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `9441284 & 0xFF`

##### Sample

```json
{
  "template" : "Invalid price, last {{insignificantDecimals}} digits must be 0",
  "error" : 9441284,
  "message" : "Invalid price, last 4 digits must be 0",
  "params" : {
    "insignificantDecimals" : 4
  }
}
```

<a id="error-DeviantOrderPrice"></a>
#### DeviantOrderPrice

* Code: 9441295
* Object: _order_ == 9 == `9441295 >> 20 & 0xFFF`
* Part: _price_ == 16 == `9441295 >> 8 & 0xFFF`
* Class: _outOfBound_ == 15 == `9441295 & 0xFF`

##### Sample

```json
{
  "template" : "The order's price {{price}} is out of deviation bounds (max-price-deviation-profit: {{maxPriceDeviationProfit}}%, max-price-deviation-loss: {{maxPriceDeviationLoss}}%, in relation to the best-bid/ask)",
  "error" : 9441295,
  "message" : "The order's price 5 is out of deviation bounds (max-price-deviation-profit: 6.0%, max-price-deviation-loss: 6.0%, in relation to the best-bid/ask)",
  "params" : {
    "price" : 5,
    "maxPriceDeviationLoss" : 6,
    "maxPriceDeviationProfit" : 6
  }
}
```

<a id="error-UnexpectedFeeAsset"></a>
#### UnexpectedFeeAsset

* Code: 9441540
* Object: _order_ == 9 == `9441540 >> 20 & 0xFFF`
* Part: _fee_ == 17 == `9441540 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `9441540 & 0xFF`

##### Sample

```json
{
  "template" : "Required one of the following fee asset: {{required}}, but given {{given}}",
  "error" : 9441540,
  "message" : "Required one of the following fee asset: {WAVES}, but given WAVES",
  "params" : {
    "given" : "WAVES",
    "required" : [ "WAVES" ]
  }
}
```

<a id="error-FeeNotEnough"></a>
#### FeeNotEnough

* Code: 9441542
* Object: _order_ == 9 == `9441542 >> 20 & 0xFFF`
* Part: _fee_ == 17 == `9441542 >> 8 & 0xFFF`
* Class: _notEnough_ == 6 == `9441542 & 0xFF`

##### Sample

```json
{
  "template" : "Required {{required}} {{assetId}} -> fee for this order, but given {{given}} {{assetId}}",
  "error" : 9441542,
  "message" : "Required 5 WAVES -> fee for this order, but given 5 WAVES",
  "params" : {
    "given" : 5,
    "assetId" : "WAVES",
    "required" : 5
  }
}
```

<a id="error-DeviantOrderMatcherFee"></a>
#### DeviantOrderMatcherFee

* Code: 9441551
* Object: _order_ == 9 == `9441551 >> 20 & 0xFFF`
* Part: _fee_ == 17 == `9441551 >> 8 & 0xFFF`
* Class: _outOfBound_ == 15 == `9441551 & 0xFF`

##### Sample

```json
{
  "template" : "The order's matcher fee {{matcherFee}} is out of deviation bounds (max-price-deviation-fee: {{maxPriceDeviationFee}}%, in relation to the best-bid/ask)",
  "error" : 9441551,
  "message" : "The order's matcher fee 5 is out of deviation bounds (max-price-deviation-fee: 6.0%, in relation to the best-bid/ask)",
  "params" : {
    "matcherFee" : 5,
    "maxPriceDeviationFee" : 6
  }
}
```

<a id="error-WrongExpiration"></a>
#### WrongExpiration

* Code: 9441798
* Object: _order_ == 9 == `9441798 >> 20 & 0xFFF`
* Part: _expiration_ == 18 == `9441798 >> 8 & 0xFFF`
* Class: _notEnough_ == 6 == `9441798 & 0xFF`

##### Sample

```json
{
  "template" : "The expiration should be at least {{currentTimestamp}} + {{minExpirationOffset}} = {{minExpiration}}, but it is {{given}}",
  "error" : 9441798,
  "message" : "The expiration should be at least 5 + 5 = 10, but it is 5",
  "params" : {
    "given" : 5,
    "minExpirationOffset" : 5,
    "minExpiration" : 10,
    "currentTimestamp" : 5
  }
}
```


### Feature errors

<a id="error-AccountFeatureUnsupported"></a>
#### AccountFeatureUnsupported

* Code: 2097923
* Object: _feature_ == 2 == `2097923 >> 20 & 0xFFF`
* Part: _account_ == 3 == `2097923 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `2097923 & 0xFF`

##### Sample

```json
{
  "template" : "An account's feature isn't yet supported, see the activation status of '{{featureName}}'",
  "error" : 2097923,
  "message" : "An account's feature isn't yet supported, see the activation status of 'The most stronger feature'",
  "params" : {
    "featureName" : "The most stronger feature"
  }
}
```

<a id="error-OrderVersionUnsupported"></a>
#### OrderVersionUnsupported

* Code: 2099459
* Object: _feature_ == 2 == `2099459 >> 20 & 0xFFF`
* Part: _order_ == 9 == `2099459 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `2099459 & 0xFF`

##### Sample

```json
{
  "template" : "The order of version {{version}} isn't yet supported, see the activation status of '{{featureName}}'",
  "error" : 2099459,
  "message" : "The order of version 1 isn't yet supported, see the activation status of 'The most stronger feature'",
  "params" : {
    "featureName" : "The most stronger feature",
    "version" : 1
  }
}
```

<a id="error-AssetFeatureUnsupported"></a>
#### AssetFeatureUnsupported

* Code: 2099971
* Object: _feature_ == 2 == `2099971 >> 20 & 0xFFF`
* Part: _asset_ == 11 == `2099971 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `2099971 & 0xFF`

##### Sample

```json
{
  "template" : "An asset's feature isn't yet supported for '{{assetId}}', see the activation status of '{{featureName}}'",
  "error" : 2099971,
  "message" : "An asset's feature isn't yet supported for 'BzgirMH', see the activation status of 'The most stronger feature'",
  "params" : {
    "featureName" : "The most stronger feature",
    "assetId" : "BzgirMH"
  }
}
```


### Account errors

<a id="error-AddressIsBlacklisted"></a>
#### AddressIsBlacklisted

* Code: 3145733
* Object: _account_ == 3 == `3145733 >> 20 & 0xFFF`
* Part: _common_ == 0 == `3145733 >> 8 & 0xFFF`
* Class: _blacklisted_ == 5 == `3145733 & 0xFF`

##### Sample

```json
{
  "template" : "The account {{address}} is blacklisted",
  "error" : 3145733,
  "message" : "The account 4h4bzCdkVY is blacklisted",
  "params" : {
    "address" : "4h4bzCdkVY"
  }
}
```

<a id="error-BalanceNotEnough"></a>
#### BalanceNotEnough

* Code: 3147270
* Object: _account_ == 3 == `3147270 >> 20 & 0xFFF`
* Part: _balance_ == 6 == `3147270 >> 8 & 0xFFF`
* Class: _notEnough_ == 6 == `3147270 & 0xFF`

##### Sample

```json
{
  "template" : "Not enough tradable balance. The order requires {{required}}, but only {{actual}} is available",
  "error" : 3147270,
  "message" : "Not enough tradable balance. The order requires {WAVES: 5, BzgirMH: 5}, but only {WAVES: 5, BzgirMH: 5} is available",
  "params" : {
    "actual" : [ [ "WAVES", 5 ], [ "BzgirMH", 5 ] ],
    "required" : [ [ "WAVES", 5 ], [ "BzgirMH", 5 ] ]
  }
}
```

<a id="error-AccountScriptReturnedError"></a>
#### AccountScriptReturnedError

* Code: 3147520
* Object: _account_ == 3 == `3147520 >> 20 & 0xFFF`
* Part: _script_ == 7 == `3147520 >> 8 & 0xFFF`
* Class: _common_ == 0 == `3147520 & 0xFF`

##### Sample

```json
{
  "template" : "The account's script of {{address}} returned the error: {{scriptError}}",
  "error" : 3147520,
  "message" : "The account's script of 4h4bzCdkVY returned the error: some string",
  "params" : {
    "address" : "4h4bzCdkVY",
    "scriptError" : "some string"
  }
}
```

<a id="error-AccountScriptException"></a>
#### AccountScriptException

* Code: 3147521
* Object: _account_ == 3 == `3147521 >> 20 & 0xFFF`
* Part: _script_ == 7 == `3147521 >> 8 & 0xFFF`
* Class: _broken_ == 1 == `3147521 & 0xFF`

##### Sample

```json
{
  "template" : "The account's script of {{address}} is broken, please contact with the owner. The returned error is {{errorName}}, the text is: {{errorText}}",
  "error" : 3147521,
  "message" : "The account's script of 4h4bzCdkVY is broken, please contact with the owner. The returned error is some string, the text is: some string",
  "params" : {
    "errorText" : "some string",
    "errorName" : "some string",
    "address" : "4h4bzCdkVY"
  }
}
```

<a id="error-AccountScriptDeniedOrder"></a>
#### AccountScriptDeniedOrder

* Code: 3147522
* Object: _account_ == 3 == `3147522 >> 20 & 0xFFF`
* Part: _script_ == 7 == `3147522 >> 8 & 0xFFF`
* Class: _denied_ == 2 == `3147522 & 0xFF`

##### Sample

```json
{
  "template" : "The account's script of {{address}} rejected the order",
  "error" : 3147522,
  "message" : "The account's script of 4h4bzCdkVY rejected the order",
  "params" : {
    "address" : "4h4bzCdkVY"
  }
}
```

<a id="error-AccountScriptUnexpectResult"></a>
#### AccountScriptUnexpectResult

* Code: 3147524
* Object: _account_ == 3 == `3147524 >> 20 & 0xFFF`
* Part: _script_ == 7 == `3147524 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `3147524 & 0xFF`

##### Sample

```json
{
  "template" : "The account's script of {{address}} is broken, please contact with the owner. The returned object is '{{invalidObject}}'",
  "error" : 3147524,
  "message" : "The account's script of 4h4bzCdkVY is broken, please contact with the owner. The returned object is 'some string'",
  "params" : {
    "address" : "4h4bzCdkVY",
    "invalidObject" : "some string"
  }
}
```

<a id="error-AccountNotSupportOrderVersion"></a>
#### AccountNotSupportOrderVersion

* Code: 3148035
* Object: _account_ == 3 == `3148035 >> 20 & 0xFFF`
* Part: _order_ == 9 == `3148035 >> 8 & 0xFFF`
* Class: _unsupported_ == 3 == `3148035 & 0xFF`

##### Sample

```json
{
  "template" : "The account {{address}} requires the version >= {{requiredVersion}}, but given {{givenVersion}}",
  "error" : 3148035,
  "message" : "The account 4h4bzCdkVY requires the version >= 1, but given 1",
  "params" : {
    "address" : "4h4bzCdkVY",
    "givenVersion" : 1,
    "requiredVersion" : 1
  }
}
```

<a id="error-ActiveOrdersLimitReached"></a>
#### ActiveOrdersLimitReached

* Code: 3148039
* Object: _account_ == 3 == `3148039 >> 20 & 0xFFF`
* Part: _order_ == 9 == `3148039 >> 8 & 0xFFF`
* Class: _limitReached_ == 7 == `3148039 & 0xFF`

##### Sample

```json
{
  "template" : "The limit of {{limit}} active orders has been reached",
  "error" : 3148039,
  "message" : "The limit of 5 active orders has been reached",
  "params" : {
    "limit" : 5
  }
}
```

<a id="error-OrderDuplicate"></a>
#### OrderDuplicate

* Code: 3148040
* Object: _account_ == 3 == `3148040 >> 20 & 0xFFF`
* Part: _order_ == 9 == `3148040 >> 8 & 0xFFF`
* Class: _duplicate_ == 8 == `3148040 & 0xFF`

##### Sample

```json
{
  "template" : "The order {{id}} has already been placed",
  "error" : 3148040,
  "message" : "The order 4jSaBhDPm3 has already been placed",
  "params" : {
    "id" : "4jSaBhDPm3"
  }
}
```


### Asset errors

<a id="error-InvalidAsset"></a>
#### InvalidAsset

* Code: 11534337
* Object: _asset_ == 11 == `11534337 >> 20 & 0xFFF`
* Part: _common_ == 0 == `11534337 >> 8 & 0xFFF`
* Class: _broken_ == 1 == `11534337 & 0xFF`

##### Sample

```json
{
  "template" : "The asset '{{assetId}}' is wrong. It should be 'WAVES' or a Base58 string",
  "error" : 11534337,
  "message" : "The asset 'some string' is wrong. It should be 'WAVES' or a Base58 string",
  "params" : {
    "assetId" : "some string"
  }
}
```

<a id="error-AssetBlacklisted"></a>
#### AssetBlacklisted

* Code: 11534341
* Object: _asset_ == 11 == `11534341 >> 20 & 0xFFF`
* Part: _common_ == 0 == `11534341 >> 8 & 0xFFF`
* Class: _blacklisted_ == 5 == `11534341 & 0xFF`

##### Sample

```json
{
  "template" : "The asset {{assetId}} is blacklisted",
  "error" : 11534341,
  "message" : "The asset BzgirMH is blacklisted",
  "params" : {
    "assetId" : "BzgirMH"
  }
}
```

<a id="error-AssetNotFound"></a>
#### AssetNotFound

* Code: 11534345
* Object: _asset_ == 11 == `11534345 >> 20 & 0xFFF`
* Part: _common_ == 0 == `11534345 >> 8 & 0xFFF`
* Class: _notFound_ == 9 == `11534345 & 0xFF`

##### Sample

```json
{
  "template" : "The asset {{assetId}} not found",
  "error" : 11534345,
  "message" : "The asset BzgirMH not found",
  "params" : {
    "assetId" : "BzgirMH"
  }
}
```

<a id="error-AssetScriptReturnedError"></a>
#### AssetScriptReturnedError

* Code: 11536128
* Object: _asset_ == 11 == `11536128 >> 20 & 0xFFF`
* Part: _script_ == 7 == `11536128 >> 8 & 0xFFF`
* Class: _common_ == 0 == `11536128 & 0xFF`

##### Sample

```json
{
  "template" : "The asset's script of {{assetId}} returned the error: {{scriptError}}",
  "error" : 11536128,
  "message" : "The asset's script of BzgirMH returned the error: some string",
  "params" : {
    "assetId" : "BzgirMH",
    "scriptError" : "some string"
  }
}
```

<a id="error-AssetScriptException"></a>
#### AssetScriptException

* Code: 11536129
* Object: _asset_ == 11 == `11536129 >> 20 & 0xFFF`
* Part: _script_ == 7 == `11536129 >> 8 & 0xFFF`
* Class: _broken_ == 1 == `11536129 & 0xFF`

##### Sample

```json
{
  "template" : "The asset's script of {{assetId}} is broken, please contact with the owner. The returned error is {{errorName}}, the text is: {{errorText}}",
  "error" : 11536129,
  "message" : "The asset's script of BzgirMH is broken, please contact with the owner. The returned error is some string, the text is: some string",
  "params" : {
    "errorText" : "some string",
    "errorName" : "some string",
    "assetId" : "BzgirMH"
  }
}
```

<a id="error-AssetScriptDeniedOrder"></a>
#### AssetScriptDeniedOrder

* Code: 11536130
* Object: _asset_ == 11 == `11536130 >> 20 & 0xFFF`
* Part: _script_ == 7 == `11536130 >> 8 & 0xFFF`
* Class: _denied_ == 2 == `11536130 & 0xFF`

##### Sample

```json
{
  "template" : "The asset's script of {{assetId}} rejected the order",
  "error" : 11536130,
  "message" : "The asset's script of BzgirMH rejected the order",
  "params" : {
    "assetId" : "BzgirMH"
  }
}
```

<a id="error-AssetScriptUnexpectResult"></a>
#### AssetScriptUnexpectResult

* Code: 11536132
* Object: _asset_ == 11 == `11536132 >> 20 & 0xFFF`
* Part: _script_ == 7 == `11536132 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `11536132 & 0xFF`

##### Sample

```json
{
  "template" : "The asset's script of {{assetId}} is broken, please contact with the owner. The returned object is '{{invalidObject}}'",
  "error" : 11536132,
  "message" : "The asset's script of BzgirMH is broken, please contact with the owner. The returned object is 'some string'",
  "params" : {
    "assetId" : "BzgirMH",
    "invalidObject" : "some string"
  }
}
```

<a id="error-AmountAssetBlacklisted"></a>
#### AmountAssetBlacklisted

* Code: 11538181
* Object: _asset_ == 11 == `11538181 >> 20 & 0xFFF`
* Part: _amount_ == 15 == `11538181 >> 8 & 0xFFF`
* Class: _blacklisted_ == 5 == `11538181 & 0xFF`

##### Sample

```json
{
  "template" : "The amount asset {{assetId}} is blacklisted",
  "error" : 11538181,
  "message" : "The amount asset BzgirMH is blacklisted",
  "params" : {
    "assetId" : "BzgirMH"
  }
}
```

<a id="error-PriceAssetBlacklisted"></a>
#### PriceAssetBlacklisted

* Code: 11538437
* Object: _asset_ == 11 == `11538437 >> 20 & 0xFFF`
* Part: _price_ == 16 == `11538437 >> 8 & 0xFFF`
* Class: _blacklisted_ == 5 == `11538437 & 0xFF`

##### Sample

```json
{
  "template" : "The price asset {{assetId}} is blacklisted",
  "error" : 11538437,
  "message" : "The price asset BzgirMH is blacklisted",
  "params" : {
    "assetId" : "BzgirMH"
  }
}
```

<a id="error-FeeAssetBlacklisted"></a>
#### FeeAssetBlacklisted

* Code: 11538693
* Object: _asset_ == 11 == `11538693 >> 20 & 0xFFF`
* Part: _fee_ == 17 == `11538693 >> 8 & 0xFFF`
* Class: _blacklisted_ == 5 == `11538693 & 0xFF`

##### Sample

```json
{
  "template" : "The fee asset {{assetId}} is blacklisted",
  "error" : 11538693,
  "message" : "The fee asset BzgirMH is blacklisted",
  "params" : {
    "assetId" : "BzgirMH"
  }
}
```


### OrderBook errors

<a id="error-OrderBookBroken"></a>
#### OrderBookBroken

* Code: 8388609
* Object: _orderBook_ == 8 == `8388609 >> 20 & 0xFFF`
* Part: _common_ == 0 == `8388609 >> 8 & 0xFFF`
* Class: _broken_ == 1 == `8388609 & 0xFF`

##### Sample

```json
{
  "template" : "The order book for {{assetPair}} is unavailable, please contact with the administrator",
  "error" : 8388609,
  "message" : "The order book for BzgirMH-WAVES is unavailable, please contact with the administrator",
  "params" : {
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    }
  }
}
```

<a id="error-OrderBookUnexpectedState"></a>
#### OrderBookUnexpectedState

* Code: 8388612
* Object: _orderBook_ == 8 == `8388612 >> 20 & 0xFFF`
* Part: _common_ == 0 == `8388612 >> 8 & 0xFFF`
* Class: _unexpected_ == 4 == `8388612 & 0xFF`

##### Sample

```json
{
  "template" : "The order book for {{assetPair}} is unexpected state, please contact with the administrator",
  "error" : 8388612,
  "message" : "The order book for BzgirMH-WAVES is unexpected state, please contact with the administrator",
  "params" : {
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    }
  }
}
```

<a id="error-OrderBookStopped"></a>
#### OrderBookStopped

* Code: 8388624
* Object: _orderBook_ == 8 == `8388624 >> 20 & 0xFFF`
* Part: _common_ == 0 == `8388624 >> 8 & 0xFFF`
* Class: _disabled_ == 16 == `8388624 & 0xFF`

##### Sample

```json
{
  "template" : "The order book for {{assetPair}} is stopped, please contact with the administrator",
  "error" : 8388624,
  "message" : "The order book for BzgirMH-WAVES is stopped, please contact with the administrator",
  "params" : {
    "assetPair" : {
      "amountAsset" : "BzgirMH",
      "priceAsset" : null
    }
  }
}
```
