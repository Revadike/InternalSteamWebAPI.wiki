# GET /reservation/ajaxgetuserstate

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/reservation/ajaxgetuserstate`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `rgReservationPackageIDs` | string | `TODO` | `TODO` |
> | `rgDepositPackageIDs` | string | `TODO` | `TODO` |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `bAlreadyReserved` | boolean | `TODO` |
> | `oReservationStatus` | number | `TODO` |
> | `bAllowedToReserve` | boolean | `TODO` |
> | `rtReserveTime` | number | `TODO` |
> | `nReservationPackage` | number | `TODO` |
> | `strReservationMessage` | object | `TODO` |
> | `nAllocatedReservationPackage` | number | `TODO` |
> | `rtAllocationExpires` | number | `TODO` |
> | `rgReservationPackageInfo[]` | array | `TODO` |
> | `rgReservationPackageInfo[].unPackageID` | number | `TODO` |
> | `rgReservationPackageInfo[].bVisible` | boolean | `TODO` |
> | `rgReservationPackageInfo[].strFormattedFinalPrice` | string | `TODO` |
> | `rgDepositPackageInfo[]` | array | `TODO` |
> | `rgDepositPackageInfo[].unPackageID` | number | `TODO` |
> | `rgDepositPackageInfo[].bVisible` | boolean | `TODO` |
> | `rgDepositPackageInfo[].strFormattedFinalPrice` | string | `TODO` |
> | `rgDepositPackageInfo[].bPurchaseable` | boolean | `TODO` |
> | `rgDepositPackageInfo[].strLocalizedMessage` | string | `TODO` |
> | `unReserveAppID` | number | `TODO` |
> | `success` | number | `TODO` |


## Example
```
GET https://store.steampowered.com/reservation/ajaxgetuserstate?rgReservationPackageIDs=[595603,595604,595605]&rgDepositPackageIDs=[595598,595601,595602]
```
```json
{
    "bAlreadyReserved": true,
    "oReservationStatus": 1,
    "bAllowedToReserve": true,
    "rtReserveTime": 1629698529,
    "nReservationPackage": 595603,
    "strReservationMessage": null,
    "nAllocatedReservationPackage": 0,
    "rtAllocationExpires": 0,
    "rgReservationPackageInfo": [
        {
            "unPackageID": 595603,
            "bVisible": true,
            "strFormattedFinalPrice": "415,--€"
        },
        {
            "unPackageID": 595604,
            "bVisible": true,
            "strFormattedFinalPrice": "549,--€"
        },
        {
            "unPackageID": 595605,
            "bVisible": true,
            "strFormattedFinalPrice": "679,--€"
        }
    ],
    "rgDepositPackageInfo": [
        {
            "unPackageID": 595598,
            "bVisible": true,
            "strFormattedFinalPrice": "4,--€",
            "bPurchaseable": true,
            "strLocalizedMessage": "Your expected order availability: After Q2 2022"
        },
        {
            "unPackageID": 595601,
            "bVisible": true,
            "strFormattedFinalPrice": "4,--€",
            "bPurchaseable": true,
            "strLocalizedMessage": "Expected order availability: After Q2 2022"
        },
        {
            "unPackageID": 595602,
            "bVisible": true,
            "strFormattedFinalPrice": "4,--€",
            "bPurchaseable": true,
            "strLocalizedMessage": "Expected order availability: After Q2 2022"
        }
    ],
    "unReserveAppID": 1675200,
    "success": 1
}
```