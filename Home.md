### DQDPay
### 懂球帝支付SDK
在项目根目录下build.gradle($root/build.gradle)添加如下repositories：

`buildscript {
    repositories {
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-release-local' }
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-snapshot-local' }
    }
}`

`allprojects {
    repositories {
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-release-local' }
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-snapshot-local' }
    }
}`

在主工程build.gradle($root/app/build.gradle)下添加dependencies：

`compile 'com.dongqiudi.library:DQDPay:0.0.3-SNAPSHOT'`

`compile 'com.tencent.mm.opensdk:wechat-sdk-android-with-mta:+' //微信SDK`

## DQDPay API：
获取DQDPay实例

`public static DQDPay instance()` 

设置DEBUG模式

`public DQDPay debug(boolean debug)`

获取订单信息（同步）

`public OrderInfoResModel requestOrderInfoSync(OrderInfoReqModel model)`

获取订单信息（异步）

`public void requestOrderInfoAsync(final OrderInfoCallback callback, final OrderInfoReqModel model)`

获取订单状态（同步）

`public OrderStatResModel requestOrderStatSync(OrderStatReqModel model)`

获取订单状态（异步）

`public void requestOrderStatAsync(final OrderStatCallback callback, final OrderStatReqModel model)`

发起微信支付

`public void payWithWeixin(Activity context, WXPayModel model)`

发起支付宝支付

` public void payWithAli(Activity activity, AliPayCallback callback, String orderId)`

## 微信支付回调

创建如下Activity：(your_package).wxapi.WXPayEntryActivity 

继承Activity，实现IWXAPIEventHandler接口；

或者直接继承DQDPay里的BaseWXPayEntryActivity类