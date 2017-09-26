# DQDOAuth SDK

## 1.build.gradle中对应位置添加这段代码

```
allprojects {
    repositories {
        jcenter()
        mavenCentral()
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-release-local' }
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-snapshot-local' }
    }
}
buildscript {
    repositories {
        maven { url 'https://maven.fabric.io/public' }
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-release-local' }
        maven { url 'http://bintray.dongqiudi.com/artifactory/libs-snapshot-local' }
    }
}
```

## 2. build.gradle引一下库

`compile ‘com.dongqiudi.library:DQDOAuth:0.0.1-SNAPSHOT'//sdk`

## 3. Manifest.xml中配这两个activity

        `<activity
            android:name="com.dongqiudi.oauth.sdk.BaseDqdEntryActivity"
            android:configChanges="orientation|keyboardHidden"
            android:exported="true"
            android:hardwareAccelerated="true"
            android:launchMode="singleTop"
            android:screenOrientation="portrait"
            android:theme="@android:style/Theme.Translucent.NoTitleBar" />

        <activity
            android:name="你们应用的包名.DqdEntryActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:exported="true"
            android:hardwareAccelerated="true"
            android:launchMode="singleTop"
            android:screenOrientation="portrait"
            android:theme="@android:style/Theme.Translucent.NoTitleBar" />`

`注:DqdEntryActivity需要继承BaseDqdEntryActivity
/**
 * 授权登录需要用的这个acitivity
 * 这个acitvity里不需要做任何操作，如果不是太明白，可以参考一下demo
 */
public class DqdEntryActivity extends BaseDqdEntryActivity {
}`

## 4. BaseApplication 注册

（1）调用方法
       ` DQDOAuth.getInstance().init(this, "10001", "x2398xkj09klok987jHP", true,
                new InitReqModel() {
                    @Override
                    public void onSuccess() {
                        Toast.makeText(app, "注册成功", Toast.LENGTH_SHORT).show();
                    }

                    @Override
                    public void onFail(int code) {
                        Toast.makeText(app, "注册失败" + code, Toast.LENGTH_SHORT).show();
                    }
                });
        DQDOAuth.getInstance().setOrderLoader(new MyOrderLoader());
`

（2）参数
       ` init(final Context context, 
        String appKey, //懂球帝提供
        String appSecret, //懂球帝提供
        boolean debug, //是否开启debug
        DqdInitCallBack callback) //登录成功回调
 注：new MyOrderLoader() 请参考《7. 获取订单晒单到懂球帝新建页》
             `

## 5.  授权登录

（1）调用方法

DQDOAuth.getInstance().login(MainActivity.this, new DqdLoginCallBack() {
                    @Override
                    public void onSuccess(LoginResModel model) {
                        if (model != null) {
                            Log.d("DqdSdk", model+"");
                            Toast.makeText(MainActivity.this, model.toString(), Toast.LENGTH_SHORT).show();
                        }
                    }

                    @Override
                    public void onFail(int i) {
                        Toast.makeText(MainActivity.this, "授权失败" + i, Toast.LENGTH_SHORT).show();
                    }
                }); 
            
（2）返回数据

`{
    "data":{
        "avatar":"http://img.dongqiud.com/upload/avatar.png",
        "name":"haha",
        "open_id":"7c23adb23skfkdsfwpee"
    }
}`

## 6. 获取用户信息

获取用户信息（同步）

`public UserResModel requestUserInfoSync(String appKey, final String openId)`

获取用户信息（异步）

`public void requestUserInfoAsync(final DqdUserInfoCallback callback, final String appKey, final String openId)`