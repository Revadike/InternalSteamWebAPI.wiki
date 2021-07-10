# POST /checkout/addfreelicense/:packageid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/checkout/addfreelicense/:packageid`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `packageid` | number | The Steam PackageID |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `ajax` | boolean | No | Whether to return JSON or the full page HTML |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | Returns empty array (`[]`) if successful |
> | `purchaseresultdetail` | number | Enum PurchaseResultDetail<ul><li>`0`: NoDetail<li>`1`: AVSFailure<li>`2`: InsufficientFunds<li>`3`: ContactSupport<li>`4`: Timeout<li>`5`: InvalidPackage<li>`6`: InvalidPaymentMethod<li>`7`: InvalidData<li>`8`: OthersInProgress<li>`9`: AlreadyPurchased<li>`10`: WrongPrice<li>`11`: FraudCheckFailed<li>`12`: CancelledByUser<li>`13`: RestrictedCountry<li>`14`: BadActivationCode<li>`15`: DuplicateActivationCode<li>`16`: UseOtherPaymentMethod<li>`17`: UseOtherFunctionSource<li>`18`: InvalidShippingAddress<li>`19`: RegionNotSupported<li>`20`: AcctIsBlocked<li>`21`: AcctNotVerified<li>`22`: InvalidAccount<li>`23`: StoreBillingCountryMismatch<li>`24`: DoesNotOwnRequiredApp<li>`25`: CanceledByNewTransaction<li>`26`: ForceCanceledPending<li>`27`: FailCurrencyTransProvider<li>`28`: FailedCyberCafe<li>`29`: NeedsPreApproval<li>`30`: PreApprovalDenied<li>`31`: WalletCurrencyMismatch<li>`32`: EmailNotValidated<li>`33`: ExpiredCard<li>`34`: TransactionExpired<li>`35`: WouldExceedMaxWallet<li>`36`: MustLoginPS3AppForPurchase<li>`37`: CannotShipToPOBox<li>`38`: InsufficientInventory<li>`39`: CannotGiftShippedGoods<li>`40`: CannotShipInternationally<li>`41`: BillingAgreementCancelled<li>`42`: InvalidCoupon<li>`43`: ExpiredCoupon<li>`44`: AccountLocked<li>`45`: OtherAbortableInProgress<li>`46`: ExceededSteamLimit<li>`47`: OverlappingPackagesInCart<li>`48`: NoWallet<li>`49`: NoCachedPaymentMethod<li>`50`: CannotRedeemCodeFromClient<li>`51`: PurchaseAmountNoSupportedByProvider<li>`52`: OverlappingPackagesInPendingTransaction<li>`53`: RateLimited<li>`54`: OwnsExcludedApp<li>`55`: CreditCardBinMismatchesType<li>`56`: CartValueTooHigh<li>`57`: BillingAgreementAlreadyExists<li>`58`: POSACodeNotActivated<li>`59`: CannotShipToCountry<li>`60`: HungTransactionCancelled<li>`61`: PaypalInternalError<li>`62`: UnknownGlobalCollectError<li>`63`: InvalidTaxAddress<li>`64`: PhysicalProductLimitExceeded<li>`65`: PurchaseCannotBeReplayed<li>`66`: DelayedCompletion<li>`67`: BundleTypeCannotBeGifted<li>`68`: BlockedByUSGov<li>`69`: ItemsReservedForCommercialUse<li>`70`: GiftAlreadyOwned<li>`71`: GiftInvalidForRecipientRegion<li>`72`: GiftPricingImbalance<li>`73`: GiftRecipientNotSpecified<li>`74`: ItemsNotAllowedForCommercialUse<li>`75`: BusinessStoreCountryCodeMismatch<li>`76`: UserAssociatedWithManyCafes<li>`77`: UserNotAssociatedWithCafe<li>`78`: AddressInvalid<li>`79`: CreditCardNumberInvalid<li>`80`: CannotShipToMilitaryPostOffice<li>`81`: BillingNameInvalidResemblesCreditCard<li>`82`: PaymentMethodTemporarilyUnavailable<li>`83`: PaymentMethodNotSupportedForProduct</ul> |
>
> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `null` | object | Returns `null` if package is not allowed. |
>
> ### 404 Not Found
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `null` | object | Returns `null` if package is not found/valid. |
>
> ### 500 Internal Server Error
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `null` | object | Returns `null` request was unsuccessful. |

## Example
```
POST https://store.steampowered.com/checkout/addfreelicense/469 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", ajax: true }
```
```json
[]
```