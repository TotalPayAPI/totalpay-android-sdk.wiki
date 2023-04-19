This page describes the TotalPay Android SDK adapters.

## Adapters

Adapter maps the raw Payment Platform API Action to the native Android SDK method.

All of the adapters listed in the TotalPaySDK class as the inner object.

For example, to acquire the SALE adapter, call the following function:

```kotlin
TotalPaySDK.Adapter.SALE
```

The acquiring of each Adapter will check the TotalPaySDK initialization status.

The `TotalPaySdkIsNotInitializedException` will be thrown in case of failed initialization.

This is the list of all possible TotalPay Android SDK Adapters:

| Adapter | Description |
|-|-|
| [`TotalPaySDK.Adapter.SALE`](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/SALE) | Creates SALE or AUTH transaction |
| [`TotalPaySDK.Adapter.CAPTURE`](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/CAPTURE) | Creates CAPTURE transaction |
| [`TotalPaySDK.Adapter.CREDITVOID`](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/CREDITVOID) | Creates REVERSAL or REFUND transaction |
| [`TotalPaySDK.Adapter.GET_TRANS_STATUS`](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/GET_TRANS_STATUS) | Gets status of the transaction in Payment Platform |
| [`TotalPaySDK.Adapter.GET_TRANS_DETAILS`](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/GET_TRANS_DETAILS) | Gets details of the order from Payment platform |
| [`TotalPaySDK.Adapter.RECURRING_SALE`](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/RECURRING_SALE) | Creates SALE or AUTH transaction using previously used cardholder data |

#### [Go to Models](https://github.com/TotalPayAPI/totalpay-android-sdk/wiki/Models)