
NetigenApi **3.3.5**

## One payment two SKU

**_paymentSku_** - to makePurchase()

**_paymentSkuInfo_**  - only info

When **pamentSku < paymentSkuInfo** and user not own item is sale time 

_* to make sale time change paymentSku_

_* to make change price change paymentSku and paymentSkuInfo_

_Example_
```
//NetigenVMFragment
viewmodel.isSaleTime(netigenSkuDetails, netigenInfoSkuDetails)

//CoreMainActivity
coreMainVM.isSaleTime(netigenSkuDetails, netigenInfoSkuDetails)

viewModel.getAppSkuDetails(FlavoursConst.NO_ADS_KEY)
   .zipLiveData(viewModel.getAppSkuDetails(FlavoursConst.NO_ADS_INFO_KEY))
   .observe(viewLifecycleOwner) {
        if(viewModel.isSaleTime(it.first, it.second)) {
	   //do something 
        }
}

```

***

## **Firebase Cloud Messaging**

**Firebase Console / Cloud Messaging / Notification/ Target/ Topic** - set **message topic** e.g. discount-premium-offer

### gradle

```
dependencies {
    implementation platform('com.google.firebase:firebase-bom:26.6.0')
    implementation 'com.google.firebase:firebase-messaging'
    implementation 'com.google.firebase:firebase-analytics'
}

```

### FirebaseMessagingService

Foreground - **onMessageReceived()**

Background - **System tray**

```
class SaleFirebaseMessagingService : FirebaseMessagingService() {

   override fun onMessageReceived(remoteMessage: RemoteMessage) {
       remoteMessage.notification.let {
           val title = remoteMessage.notification?.title
           val message = remoteMessage.notification?.body
           if (title != null && message != null) {
               //show notification 
           }
       }
   }

   override fun onNewToken(token: String) {
       //token to test FCM
       Log.e("FIREBASE", "Refreshed token: $token")
   }

   companion object {
       // topic form Firebase Console
       const val FCM_PREMIUM_SALE_TOPIC = "discount-premium-offer"
   }
}
```

### MainActivity


```
private fun subscribeToSaleFCM() {
   FirebaseMessaging.getInstance().subscribeToTopic(FCM_PREMIUM_SALE_TOPIC)
}
```


### NetigenSkuDetails

NetigenSkuDetails.EMPTY_PRICE  =  --,--

**NetigenSkuDetails().getDoublePrice()** - convert priceAmountMicros from micro-units  to Double

**NetigenSkuDetails().replacePrice(price)** - replace old price with new one

_Example_

`netigenSkuDetails.replacePrice(netigenSkuDetails.getDouble() / 2)`








