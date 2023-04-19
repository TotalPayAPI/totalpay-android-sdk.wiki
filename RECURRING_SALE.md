This page describes the TotalPay Android SDK RECURRING_SALE Adapter.

## Overview

Recurring payments are commonly used to create new transactions based on already stored cardholder information from previous operations. 
 
RECURRING_SALE request has same logic as SALE request, the only difference is that you need to provide primary transaction id, and this request will create a secondary transaction with previously used cardholder data from primary transaction. 

![](https://github.com/TotalPayAPI/totalpay-android-sdk/blob/main/media/recurring-sale.gif)

## RECURRING_SALE

1. The RECURRING_SALE Adapter operation method based on the cardholder data:

```kotlin
/**
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param auth indicates that transaction must be only authenticated, but not captured.
 * @param callback the [TotalPaySaleCallback].
 */
fun execute(
    @NonNull
    order: TotalPayOrder,
    @NonNull
    options: TotalPayRecurringOptions,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @NonNull
    auth: Boolean,
    @NonNull
    callback: TotalPaySaleCallback
)
```

2. The RECURRING_SALE Adapter operation method based on the hash data:

```kotlin
/**
 * @param hash special signature to validate your request to payment platform.
 * @param auth indicates that transaction must be only authenticated, but not captured.
 * @param callback the [TotalPaySaleCallback].
 */
fun execute(
    @NonNull
    order: TotalPayOrder,
    @NonNull
    options: TotalPayRecurringOptions,
    @NonNull
    hash: String,
    @NonNull
    auth: Boolean,
    @NonNull
    callback: TotalPaySaleCallback
)
```

Response from Payment Platform is the same as by SALE command, except for the value of the difference parameter "action=RECURRING_SALE".

3. The `TotalPaySaleCallback` results:

| Result | Description |
|-|-|
| `TotalPaySaleResult.Success` | success result. |
| `TotalPaySaleResult.Decline` | result with the decline reason. |
| `TotalPaySaleResult.Recurring` | result with the recurring parameters. |
| `TotalPaySaleResult.Secure3D` | result with the redirect parameters. |

#### [Go to SALE](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/SALE)