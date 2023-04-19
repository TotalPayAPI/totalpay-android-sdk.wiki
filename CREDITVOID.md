This page describes the TotalPay Android SDK CREDITVOID Adapter.

## Overview

CREDITVOID request is used to complete both REFUND and REVERSAL transactions:

- REVERSAL transaction is used to cancel hold from funds on card account, previously authorized by AUTH transaction.
- REFUND transaction is used to return funds to card account, previously submitted by SALE or CAPTURE transactions.  
  

![](https://github.com/TotalPayAPI/totalpay-android-sdk/blob/main/media/creditvoid.gif)

## CREDITVOID 

1. The CREDITVOID Adapter operation method based on the cardholder data:

```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [TotalPayCreditvoidCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: TotalPayCreditvoidCallback
)
```

2. The CREDITVOID Adapter operation method based on the hash data:
```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [TotalPayCreditvoidCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: TotalPayCreditvoidCallback
)
```
 
3. The `TotalPayCreditvoidCallback` results:

| Result | Description |
|-|-|
| `TotalPayCreditvoidResult.Success` | success result. |

#### [Go to GET_TRANS_STATUS](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/GET_TRANS_STATUS)