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
| 20 | 19 | marketOrder |
| 21 | 20 | rate |
| 22 | 100 | producer |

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
| 7 | 1048577 | request | common | broken | [InvalidJson](#error-InvalidJson) |
| 8 | 1048580 | request | common | unexpected | [CancelRequestIsIncomplete](#error-CancelRequestIsIncomplete) |
| 9 | 1048590 | request | common | stopping | [RequestTimeout](#error-RequestTimeout) |
| 10 | 1051904 | request | signature | common | [RequestInvalidSignature](#error-RequestInvalidSignature) |
| 11 | 2097923 | feature | account | unsupported | [AccountFeatureUnsupported](#error-AccountFeatureUnsupported) |
| 12 | 2099459 | feature | order | unsupported | [OrderVersionUnsupported](#error-OrderVersionUnsupported) |
| 13 | 2099971 | feature | asset | unsupported | [AssetFeatureUnsupported](#error-AssetFeatureUnsupported) |
| 14 | 3145733 | account | common | blacklisted | [AddressIsBlacklisted](#error-AddressIsBlacklisted) |
| 15 | 3147270 | account | balance | notEnough | [BalanceNotEnough](#error-BalanceNotEnough) |
| 16 | 3147520 | account | script | common | [AccountScriptReturnedError](#error-AccountScriptReturnedError) |
| 17 | 3147521 | account | script | broken | [AccountScriptException](#error-AccountScriptException) |
| 18 | 3147522 | account | script | denied | [AccountScriptDeniedOrder](#error-AccountScriptDeniedOrder) |
| 19 | 3147524 | account | script | unexpected | [AccountScriptUnexpectResult](#error-AccountScriptUnexpectResult) |
| 20 | 3148035 | account | order | unsupported | [AccountNotSupportOrderVersion](#error-AccountNotSupportOrderVersion) |
| 21 | 3148039 | account | order | limitReached | [ActiveOrdersLimitReached](#error-ActiveOrdersLimitReached) |
| 22 | 3148040 | account | order | duplicate | [OrderDuplicate](#error-OrderDuplicate) |
| 23 | 5245184 | exchangeTx | order | common | [CanNotCreateExchangeTransaction](#error-CanNotCreateExchangeTransaction) |
| 24 | 8388609 | orderBook | common | broken | [OrderBookBroken](#error-OrderBookBroken) |
| 25 | 8388612 | orderBook | common | unexpected | [OrderBookUnexpectedState](#error-OrderBookUnexpectedState) |
| 26 | 8388624 | orderBook | common | disabled | [OrderBookStopped](#error-OrderBookStopped) |
| 27 | 9437184 | order | common | common | [OrderCommonValidationFailed](#error-OrderCommonValidationFailed) |
| 28 | 9437191 | order | common | limitReached | [OrderFull](#error-OrderFull) |
| 29 | 9437193 | order | common | notFound | [OrderNotFound](#error-OrderNotFound) |
| 30 | 9437194 | order | common | canceled | [OrderCanceled](#error-OrderCanceled) |
| 31 | 9437195 | order | common | immutable | [OrderFinalized](#error-OrderFinalized) |
| 32 | 9439746 | order | version | denied | [OrderVersionDenied](#error-OrderVersionDenied) |
| 33 | 9439747 | order | version | unsupported | [UnsupportedOrderVersion](#error-UnsupportedOrderVersion) |
| 34 | 9440260 | order | pubKey | unexpected | [UnexpectedSender](#error-UnexpectedSender) |
| 35 | 9440512 | order | signature | common | [OrderInvalidSignature](#error-OrderInvalidSignature) |
| 36 | 9440770 | order | assetPair | denied | [AssetPairIsDenied](#error-AssetPairIsDenied) |
| 37 | 9440771 | order | assetPair | unsupported | [OrderAssetPairReversed](#error-OrderAssetPairReversed) |
| 38 | 9440776 | order | assetPair | duplicate | [AssetPairSameAssets](#error-AssetPairSameAssets) |
| 39 | 9441026 | order | amount | denied | [OrderInvalidAmount](#error-OrderInvalidAmount) |
| 40 | 9441282 | order | price | denied | [OrderInvalidPrice](#error-OrderInvalidPrice) |
| 41 | 9441284 | order | price | unexpected | [PriceLastDecimalsMustBeZero](#error-PriceLastDecimalsMustBeZero) |
| 42 | 9441286 | order | price | notEnough | [OrderInvalidPriceLevel](#error-OrderInvalidPriceLevel) |
| 43 | 9441295 | order | price | outOfBound | [DeviantOrderPrice](#error-DeviantOrderPrice) |
| 44 | 9441540 | order | fee | unexpected | [UnexpectedFeeAsset](#error-UnexpectedFeeAsset) |
| 45 | 9441542 | order | fee | notEnough | [FeeNotEnough](#error-FeeNotEnough) |
| 46 | 9441551 | order | fee | outOfBound | [DeviantOrderMatcherFee](#error-DeviantOrderMatcherFee) |
| 47 | 9441798 | order | expiration | notEnough | [WrongExpiration](#error-WrongExpiration) |
| 48 | 11534337 | asset | common | broken | [InvalidAsset](#error-InvalidAsset) |
| 49 | 11534341 | asset | common | blacklisted | [AssetBlacklisted](#error-AssetBlacklisted) |
| 50 | 11534345 | asset | common | notFound | [AssetNotFound](#error-AssetNotFound) |
| 51 | 11536128 | asset | script | common | [AssetScriptReturnedError](#error-AssetScriptReturnedError) |
| 52 | 11536129 | asset | script | broken | [AssetScriptException](#error-AssetScriptException) |
| 53 | 11536130 | asset | script | denied | [AssetScriptDeniedOrder](#error-AssetScriptDeniedOrder) |
| 54 | 11536132 | asset | script | unexpected | [AssetScriptUnexpectResult](#error-AssetScriptUnexpectResult) |
| 55 | 11538181 | asset | amount | blacklisted | [AmountAssetBlacklisted](#error-AmountAssetBlacklisted) |
| 56 | 11538437 | asset | price | blacklisted | [PriceAssetBlacklisted](#error-PriceAssetBlacklisted) |
| 57 | 11538693 | asset | fee | blacklisted | [FeeAssetBlacklisted](#error-FeeAssetBlacklisted) |
| 58 | 19922960 | marketOrder | common | disabled | [MarketOrderCancel](#error-MarketOrderCancel) |
| 59 | 19927055 | marketOrder | price | outOfBound | [InvalidMarketOrderPrice](#error-InvalidMarketOrderPrice) |
| 60 | 20971529 | rate | common | notFound | [RateNotFound](#error-RateNotFound) |
| 61 | 20971531 | rate | common | immutable | [WavesImmutableRate](#error-WavesImmutableRate) |
| 62 | 20971535 | rate | common | outOfBound | [NonPositiveAssetRate](#error-NonPositiveAssetRate) |

## Detailed errors

### Common errors

<a id="error-MatcherIsStarting"></a>
#### MatcherIsStarting

Code: 13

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

Code: 14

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

Code: 515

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

Code: 528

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

Code: 3076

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

Code: 25601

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

Code: 5245184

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


### Rate errors

<a id="error-RateNotFound"></a>
#### RateNotFound

Code: 20971529

##### Sample

```json
{
  "template" : "The rate for the asset {{assetId}} was not specified",
  "error" : 20971529,
  "message" : "The rate for the asset WAVES was not specified",
  "params" : {
    "assetId" : "WAVES"
  }
}
```

<a id="error-WavesImmutableRate"></a>
#### WavesImmutableRate

Code: 20971531

##### Sample

```json
{
  "template" : "The rate for {{assetId}} cannot be changed",
  "error" : 20971531,
  "message" : "The rate for WAVES cannot be changed",
  "params" : {
    "assetId" : "WAVES"
  }
}
```

<a id="error-NonPositiveAssetRate"></a>
#### NonPositiveAssetRate

Code: 20971535

##### Sample

```json
{
  "template" : "Asset rate should be positive",
  "error" : 20971535,
  "message" : "Asset rate should be positive"
}
```


### Request errors

<a id="error-InvalidJson"></a>
#### InvalidJson

Code: 1048577

##### Sample

```json
{
  "template" : "The provided JSON contains invalid fields: {{invalidFields}}. Check the documentation",
  "error" : 1048577,
  "message" : "The provided JSON contains invalid fields: some string. Check the documentation",
  "params" : {
    "invalidFields" : [ "some string" ]
  }
}
```

<a id="error-CancelRequestIsIncomplete"></a>
#### CancelRequestIsIncomplete

Code: 1048580

##### Sample

```json
{
  "template" : "Either timestamp or orderId must be specified",
  "error" : 1048580,
  "message" : "Either timestamp or orderId must be specified"
}
```

<a id="error-RequestTimeout"></a>
#### RequestTimeout

Code: 1048590

##### Sample

```json
{
  "template" : "Request timed out. Please retry later",
  "error" : 1048590,
  "message" : "Request timed out. Please retry later"
}
```

<a id="error-RequestInvalidSignature"></a>
#### RequestInvalidSignature

Code: 1051904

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

Code: 9437184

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

Code: 9437191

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

Code: 9437193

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

Code: 9437194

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

Code: 9437195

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

<a id="error-OrderVersionDenied"></a>
#### OrderVersionDenied

Code: 9439746

##### Sample

```json
{
  "template" : "The orders of version {{version}} are denied by matcher. Allowed order versions are: {{allowedOrderVersions}}",
  "error" : 9439746,
  "message" : "The orders of version 1 are denied by matcher. Allowed order versions are: 1",
  "params" : {
    "allowedOrderVersions" : [ 1 ],
    "version" : 1
  }
}
```

<a id="error-UnsupportedOrderVersion"></a>
#### UnsupportedOrderVersion

Code: 9439747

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

Code: 9440260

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

Code: 9440512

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

<a id="error-AssetPairIsDenied"></a>
#### AssetPairIsDenied

Code: 9440770

##### Sample

```json
{
  "template" : "Trading is denied for the {{assetPair}} asset pair",
  "error" : 9440770,
  "message" : "Trading is denied for the BzgirMH-WAVES asset pair",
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

Code: 9440771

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

Code: 9440776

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

Code: 9441026

##### Sample

```json
{
  "template" : "The order's amount {{amount}} does not meet matcher's requirements: max amount = {{max}}, min amount = {{min}}, step amount = {{step}}",
  "error" : 9441026,
  "message" : "The order's amount 0.00000005 BzgirMH does not meet matcher's requirements: max amount = 6, min amount = 6, step amount = 6",
  "params" : {
    "amount" : {
      "volume" : "0.00000005",
      "assetId" : "BzgirMH"
    },
    "min" : "6",
    "max" : "6",
    "step" : "6"
  }
}
```

<a id="error-OrderInvalidPrice"></a>
#### OrderInvalidPrice

Code: 9441282

##### Sample

```json
{
  "template" : "The order's price {{price}} does not meet matcher's requirements: max price = {{max}}, min price = {{min}}, step price = {{step}}",
  "error" : 9441282,
  "message" : "The order's price 0.00000005 does not meet matcher's requirements: max price = 6, min price = 6, step price = 6",
  "params" : {
    "min" : "6",
    "max" : "6",
    "price" : "0.00000005",
    "step" : "6"
  }
}
```

<a id="error-PriceLastDecimalsMustBeZero"></a>
#### PriceLastDecimalsMustBeZero

Code: 9441284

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

<a id="error-OrderInvalidPriceLevel"></a>
#### OrderInvalidPriceLevel

Code: 9441286

##### Sample

```json
{
  "template" : "The buy order's price {{price}} does not meet matcher's requirements: price >= {{tickSize}} (actual tick size). Orders can not be placed into level with price 0",
  "error" : 9441286,
  "message" : "The buy order's price 0.00000005 does not meet matcher's requirements: price >= 0.00000005 (actual tick size). Orders can not be placed into level with price 0",
  "params" : {
    "price" : "0.00000005",
    "tickSize" : "0.00000005"
  }
}
```

<a id="error-DeviantOrderPrice"></a>
#### DeviantOrderPrice

Code: 9441295

##### Sample

```json
{
  "template" : "The buy order's price {{price}} is out of deviation bounds. It should meet the following matcher's requirements: {{bestBidPercent}}% of best bid price <= order price <= {{bestAskPercent}}% of best ask price",
  "error" : 9441295,
  "message" : "The buy order's price 0.00000005 is out of deviation bounds. It should meet the following matcher's requirements: 94% of best bid price <= order price <= 106% of best ask price",
  "params" : {
    "bestBidPercent" : "94",
    "price" : "0.00000005",
    "bestAskPercent" : "106"
  }
}
```

<a id="error-UnexpectedFeeAsset"></a>
#### UnexpectedFeeAsset

Code: 9441540

##### Sample

```json
{
  "template" : "Required one of the following fee asset: {{required}}. But given \"WAVES\" as Base58 string. Remove this field if you want to specify WAVES in JSON",
  "error" : 9441540,
  "message" : "Required one of the following fee asset: WAVES. But given \"WAVES\" as Base58 string. Remove this field if you want to specify WAVES in JSON",
  "params" : {
    "required" : [ "WAVES" ]
  }
}
```

<a id="error-FeeNotEnough"></a>
#### FeeNotEnough

Code: 9441542

##### Sample

```json
{
  "template" : "Required {{required}} as fee for this order, but given {{given}}",
  "error" : 9441542,
  "message" : "Required 0.00000005 WAVES as fee for this order, but given 0.00000005 WAVES",
  "params" : {
    "given" : {
      "volume" : "0.00000005",
      "assetId" : "WAVES"
    },
    "required" : {
      "volume" : "0.00000005",
      "assetId" : "WAVES"
    }
  }
}
```

<a id="error-DeviantOrderMatcherFee"></a>
#### DeviantOrderMatcherFee

Code: 9441551

##### Sample

```json
{
  "template" : "The buy order's matcher fee {{matcherFee}} is out of deviation bounds. It should meet the following matcher's requirements: matcher fee >= {{bestAskFeePercent}}% of fee which should be paid in case of matching with best ask",
  "error" : 9441551,
  "message" : "The buy order's matcher fee 0.00000005 WAVES is out of deviation bounds. It should meet the following matcher's requirements: matcher fee >= 94% of fee which should be paid in case of matching with best ask",
  "params" : {
    "matcherFee" : {
      "volume" : "0.00000005",
      "assetId" : "WAVES"
    },
    "bestAskFeePercent" : "94"
  }
}
```

<a id="error-WrongExpiration"></a>
#### WrongExpiration

Code: 9441798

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

Code: 2097923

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

Code: 2099459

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

Code: 2099971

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

Code: 3145733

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

Code: 3147270

##### Sample

```json
{
  "template" : "Not enough tradable balance. The order requires {{required}}, but available are {{actual}}",
  "error" : 3147270,
  "message" : "Not enough tradable balance. The order requires 0.00000005 WAVES and 0.00000005 BzgirMH, but available are 0.00000005 WAVES and 0.00000005 BzgirMH",
  "params" : {
    "actual" : {
      "WAVES" : "0.00000005",
      "BzgirMH" : "0.00000005"
    },
    "required" : {
      "WAVES" : "0.00000005",
      "BzgirMH" : "0.00000005"
    }
  }
}
```

<a id="error-AccountScriptReturnedError"></a>
#### AccountScriptReturnedError

Code: 3147520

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

Code: 3147521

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

Code: 3147522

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

Code: 3147524

##### Sample

```json
{
  "template" : "The account's script of {{address}} is broken, please contact with the owner. The returned object is '{{returnedObject}}'",
  "error" : 3147524,
  "message" : "The account's script of 4h4bzCdkVY is broken, please contact with the owner. The returned object is 'some string'",
  "params" : {
    "address" : "4h4bzCdkVY",
    "returnedObject" : "some string"
  }
}
```

<a id="error-AccountNotSupportOrderVersion"></a>
#### AccountNotSupportOrderVersion

Code: 3148035

##### Sample

```json
{
  "template" : "The account {{address}} requires the version >= {{required}}, but given {{given}}",
  "error" : 3148035,
  "message" : "The account 4h4bzCdkVY requires the version >= 1, but given 1",
  "params" : {
    "given" : 1,
    "address" : "4h4bzCdkVY",
    "required" : 1
  }
}
```

<a id="error-ActiveOrdersLimitReached"></a>
#### ActiveOrdersLimitReached

Code: 3148039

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

Code: 3148040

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

Code: 11534337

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

Code: 11534341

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

Code: 11534345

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

Code: 11536128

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

Code: 11536129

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

Code: 11536130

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

Code: 11536132

##### Sample

```json
{
  "template" : "The asset's script of {{assetId}} is broken, please contact with the owner. The returned object is '{{returnedObject}}'",
  "error" : 11536132,
  "message" : "The asset's script of BzgirMH is broken, please contact with the owner. The returned object is 'some string'",
  "params" : {
    "assetId" : "BzgirMH",
    "returnedObject" : "some string"
  }
}
```

<a id="error-AmountAssetBlacklisted"></a>
#### AmountAssetBlacklisted

Code: 11538181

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

Code: 11538437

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

Code: 11538693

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

Code: 8388609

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

Code: 8388612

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

Code: 8388624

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


### MarketOrder errors

<a id="error-MarketOrderCancel"></a>
#### MarketOrderCancel

Code: 19922960

##### Sample

```json
{
  "template" : "The market order {{id}} cannot be cancelled manually",
  "error" : 19922960,
  "message" : "The market order 4jSaBhDPm3 cannot be cancelled manually",
  "params" : {
    "id" : "4jSaBhDPm3"
  }
}
```

<a id="error-InvalidMarketOrderPrice"></a>
#### InvalidMarketOrderPrice

Code: 19927055

##### Sample

```json
{
  "template" : "Price of the buy market order ({{orderPrice}}) is too low for its full execution with the current market state",
  "error" : 19927055,
  "message" : "Price of the buy market order (0.00000005) is too low for its full execution with the current market state",
  "params" : {
    "orderPrice" : "0.00000005"
  }
}
```
