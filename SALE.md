This page describes the TotalPay Android SDK SALE Adapter.

## Overview

Payment Platform supports two main operation type: Single Message System (SMS) and Dual Message System (DMS).

- SMS is represented by SALE transaction. It is used for authorization and capture at a time. This operation is commonly used for immediate payments. 
- DMS is represented by AUTH and CAPTURE  transactions. AUTH  is used for authorization only, without capture.  This operation used to hold the funds on card account (for example to check card validity).

SALE request is used to make both SALE and AUTH transactions.

If you want to make AUTH transaction, you need to use parameter auth with value Y.

If you want to send a payment for the specific sub-account (channel), you need to use channel_id, that specified in your Payment Platform account settings. 

![](https://github.com/TotalPayAPI/totalpay-android-sdk/blob/main/media/sale.gif)

## SALE

1. The SALE Adapter operation method:

```kotlin
/**
 * @param termUrl3ds URL to which Customer should be returned after 3D-Secure. String up to 1024 characters.
 * @param auth indicates that transaction must be only authenticated, but not captured (AUTH or SALE).
 * @param callback the [TotalPaySaleCallback].
 */
fun execute(
    @NonNull
    order: TotalPaySaleOrder,
    @NonNull
    card: TotalPayCard,
    @NonNull
    payer: TotalPayPayer,
    @NonNull
    termUrl3ds: String,
    @Nullable
    options: TotalPaySaleOptions? = null,
    @NonNull
    auth: Boolean,
    @NonNull
    callback: TotalPaySaleCallback
)
```

If your account supports 3D-Secure, transaction result will be sent to your Notification URL. 
 
2. The `TotalPaySaleCallback` results:

| Result | Description |
|-|-|
| `TotalPaySaleResult.Success` | success result. |
| `TotalPaySaleResult.Decline` | result with the decline reason. |
| `TotalPaySaleResult.Recurring` | result with the recurring parameters. |
| `TotalPaySaleResult.Secure3D` | result with the redirect parameters. |

#### [Go to CAPTURE](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/CAPTURE)