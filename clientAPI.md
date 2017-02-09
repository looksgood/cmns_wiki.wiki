
# 接入流程

## 接入开放平台

#### 注册账号

注册并登录[YunOS开放平台](http://open.yunos.com)，并按照系统提示完成身份验证、手机号绑定等。

#### 创建应用

进入“控制台”，左侧栏中中打开应用配置并创建应用，按要求填写应用信息，如下图，创建应用后请等待工作人员审核，审核通过后继续。

![](https://github.com/looksgood/cmns_wiki/blob/master/resource/1.png)

注：

-   提交应用即可测试，不需要等待审核通过，审核通过后，才可上线。
-   如果应用apk文件比较大，生成SDK的时候建议生成一个同样包名和实际应用的keystore进行上传，以节约时间。

#### 获取appKey

进入[应用管理](http://open.yunos.com/app/list)页，点击“查看”，如图：

![](https://github.com/looksgood/cmns_wiki/blob/master/resource/2.png)

可以看到应用的appKey，SDK的接入需要此appKey。

#### 获取安全图片

1.  点击左侧列表”客户端SDK下载“，在右侧会显示目前已经上传的SDK，然后“点击下载”，在下载的文件里面，找到res/drawable/yw_1222.jpg，这就是安全图片，如下图：

![](https://github.com/looksgood/cmns_wiki/blob/master/resource/3.png)

![](https://github.com/looksgood/cmns_wiki/blob/master/resource/4.png)

## SDK引入

1.  引入SDK中的cmns_sdk_2.3.0.jar。
2.  引入安全保镖，包括SecurityBodySDK.jar，SecurityGuardSDK.jar，libsgmain.so，libsgsecuritybody.so。
3.  拷贝资源文件，包括
    -   安全图片yw_1222.jpg，即上面步骤中获取的安全图片。
    -   两张CMNS SDK的图片资源文件ic_notification.png，ic_large.png
4.  在AndroidMainfest.xml中增加内容：

-   增加权限

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="yunos.permission.ACCESS_CMNS" />
```

注：在Android 5.0或者更高版本，`android.permission.READ_PHONE_STATE`与`WRITE_EXTERNAL_STORAGE`可能需要动态申请，申请方式为：

```java
ActivityCompat.requestPermissions(this, new String[] {
      Manifest.permission.READ_PHONE_STATE, Manifest.permission.WRITE_EXTERNAL_STORAGE}, 0);
```

-   增加receiver

```xml
<receiver android:name="com.yunos.cmns.CMNSMessageReceiver">
  <intent-filter>
    <action android:name="com.yunos.cmns.intent.SEND_NOTIFICATION"/>
    <action android:name="com.yunos.cmns.intent.CANCEL_NOTIFICATION"/>
    <action android:name="com.yunos.cmns.intent.PASSTHROUGH"/>
    <action android:name="com.yunos.cmns.intent.NOTIFICATION_CLICKED"/>
    <action android:name="com.yunos.cmns.intent.NOTIFICATION_REMOVE"/>
    <!-- 注意：在YunOS上，需要增加自己的包名，在Android上，不需要此项 -->
    <action android:name="your package name"/>
  </intent-filter>
</receiver>
```

-   增加service

```xml
<service
         android:name="com.yunos.cmns.service.CMNSService"
         android:exported="true"
         android:process="com.yunos.cmns.service.remote.CMNSService">
  <intent-filter>
    <category android:name="android.intent.category.DEFAULT" />
    <action android:name="com.yunos.cmns.service.CMNSService" />
  </intent-filter>
</service>
```

## CMNS接口

#### 初始化

描述：CMNS SDK初始化

接口原型：

```java
/** CMNS SDK初始化
 * @param applicationContext Context 应用Context
 * @param listener CMNSASyncListener 初始化完成后的回调
*/
void init(Context applicationContext, CMNSASyncInitListener listener);
```

其中`CMNSASyncInitListener`如下:

```java
public interface CMNSASyncInitListener {
  	/** CMNSASyncListener
     * @param errorCode int 返回码，0表示成功，错误码详见CMNSError.java
    */
    void onInit(int errorCode);
}
```

调用示例:

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        CMNSClient.getInstance().init(this, new CMNSASyncInitListener() {
            @Override
            public void onInit(final int errorCode) {
				Log.d(TAG, "init " + errorCode == CMNSErrorCode.ERROR_OK ? "success" : "failed");
            }
        });
    }
}
```

注：`init`接口需要的Context必须为Application的Context。



#### 消息监听

描述：设置消息监听可以收到CMNS服务端下发的透传消息、通知消息、富媒体消息。

接口原型：

```java
/**
 * @param listener CMNSMessageListener 消息回调
 */
void setMessageListener(CMNSMessageListener listener);
```

其中相关类与方法如下：

```java
public class CMNSMessage {
  	/** 获取消息的id
  	 * @return long 消息id
  	 */
  	public long getMessageId();
  
  	/** 获取消息主体内容
  	 * @return String 消息主体内容
  	 */
    public String getPayload();
}

// CMNSRichMessage继承自CMNSMessage，拥有getMessageId和getPayload方法。
public class CMNSRichMessage extends CMNSMessage {
  	/** 获取消息的撤回码，用此撤回码，可以将富媒体消息撤回
  	 * @return String 消息撤回码
  	 */
  	public String getCancelKey();
  
  	/** 获取富媒体模版，用于富媒体消息的展示
  	 * @return String 富媒体模版
  	 */
  	public String getRichTemplate();
  
  	/** 获取富媒体消息元数据，此元数据用于消息的降级
  	 * @return String 消息元数据
  	 */
	public String getMetaInfo();
  
  	/** 富媒体消息降级为普通通知消息
  	 * @param metaInfo String 消息元数据，从getMetaInfo获取
  	 */
  	public static void degrade(String metaInfo);
}

interface CMNSMessageListener {
  	/** 当收到CMNS服务端透传的消息时回调
  	 * @param context Context
     * @param msg CMNSMessage 透传的消息
    */
    void onPassThroughMessage(Context context, CMNSMessage msg);

  	/** 当用户点击通知中心消息的时回调
  	 * @param context Context
     * @param msg CMNSMessage 通知中心点击的消息
    */
    void onNotificationClicked(Context context, CMNSMessage msg);

  	/** 当收到富媒体消息的时候回调
  	 * @param context Context
  	 * @param msg CMNSRichMessage 收到的富媒体消息
  	*/
    void onRichMessage(Context context, CMNSRichMessage msg);
}
```

调用示例:

```java
CMNSClient.getInstance().setMessageListener(new CMNSMessageListener() {
    // 透传消息回调，CMNSMessage为CMNS服务端下发的回调消息。
    @Override
    public void onPassThroughMessage(Context context, CMNSMessage msg) {
		Log.d(TAG, "pass mid: " + msg.getMessageId() + "\tmsg: " + msg.getPayload());
    }

    // 通知中心点击事件，在用户手动点击通知中心消息后回调，CMNSMessage为CMNS服务端下发的通知消息。
    @Override
    public void onNotificationClicked(Context context, CMNSMessage msg) {
      	Log.d(TAG, "click mid: " + msg.getMessageId() + "\tmsg: " + msg.getPayload());
    }

    // 富媒体消息，CMNSRichMessage为CMNS服务端下发的富媒体消息。
    @Override
    public void onRichMessage(Context context, CMNSRichMessage msg) {
      	Log.d(TAG, "rich message mid: " + msg.getMessageId() + "\tmsg: " + msg.getPayload() + "\ttemplate: " + msg.getRichTemplate());
      	// 将富媒体消息降级为普通通知消息
      	CMNSRichMessage.degrade(msg.getMetaInfo());
    }
});
```



#### 获取设备token

描述：CMNS服务端颁发设备token，应用服务端可以通过此token，将消息发到指定的设备上。

接口原型：

```java
/**
 * @param listener CMNSGetDeviceTokenListener 获取token回调
 */
void getDeviceToken(CMNSGetDeviceTokenListener listener);
```

接口需要的相关类与方法如下：

```java
interface CMNSGetDeviceTokenListener {
  	/** 获取设备token回调
  	 * @param errorCode int 错误码，详见CMNSErrorCode.java
  	 * @param token String 设备token
  	 */
    void onGetDeviceToken(int errorCode, String token);
}
```

调用示例:

```java
CMNSClient.getInstance().getDeviceToken(new CMNSGetDeviceTokenListener() {
    @Override
    public void onGetDeviceToken(final int errorCode, final String token) {
		Log.d(TAG, "getDeviceToken errorCode:" + errorCode + "\ttoken: " + token);
    }
});
```



#### 获取CMNS SDK连接状态

描述：获取CMNS SDK长连接通道状态（是否在线）。

接口原型：

```java
/**
 * @return isConnected boolean 设备是否在线
 */
boolean isConnected();
```

调用示例:

```java
boolean isConnnected = CMNSClient.getInstance().isConnecte();
Log.d("CMNS", "connect status: " + isConnected ? "connected" : "disconnected");
```



#### 设备建联

描述：CMNS SDK连接CMNS服务端，建联长连接通道。

接口原型：

```java
/** CMNS建联，如果建联不成功，CMNS内部会等待重试直到成功，成功后再回调
 *  如果回调错误了，表示此错误不能通过重试解决。
 *  如果中间因为网络断开等情况导致CMNS连接断开，CMNS内部也会等待重试，connect方法只需要调用一次
 * @param listener CMNSConnectionListener 建联回调
 */
void connect(CMNSConnectionListener listener);
```

接口需要的相关类与方法如下：

```java
public interface CMNSConnectionListener {
  	/** CMNS通道建联回调
  	 * @param errorCode int 错误码，详见CMNSErrorCode.java
  	 */
    void onConnect(int errorCode);
}
```

调用示例:

```java
CMNSClient.getInstance().connect(new CMNSConnectionListener() {
    @Override
    public void onConnect(final int errorCode) {
      	Log.d(TAG, "onConnect: " + errroCode);
    }
});
```



#### 设备打标

描述：给当前设备设置一个tag，每个appKey最多可以设置10个tag，每个tag不能超过45个字符。

接口原型：

```java
/**
 * @param tag String 设备标签
 * @param listener CMNSUpdateListener 标签更新回调
 */
void setTag(String tag, CMNSUpdateListener listener);
```

接口需要的相关类与方法如下：

```java
interface CMNSUpdateTagListener {
    /** 获取tag回调
     * @param errorCode int 设置标签错误码，详见CMNSErrorCode.java
     */
    void onUpdateTag(int errorCode);
}
```

调用示例：

```java
CMNSClient.getInstance().setTag("小清新", new CMNSUpdateTagListener() {
    @Override
    public void onUpdateTag(final int errorCode) {
      	Log.d(TAG, "onSetTag: " + errorCode);
    }
});
```



#### 删除标签

描述：删除当前设备的一个标签，每个appKey最多可以设置10个tag。

接口原型：

```java
/**
 * @param tag String 设备标签
 * @param listener CMNSUpdateListener 标签更新回调
 */
void delTag(String tag, CMNSUpdateListener listener);
```

接口需要的相关类与方法如下：

```java
interface CMNSUpdateTagListener {
    /** 获取tag回调
     * @param errorCode int 删除标签错误码，详见CMNSErrorCode.java
     */
    void onUpdateTag(int errorCode);
}
```

调用示例：

```java
CMNSClient.getInstance().delTag("小清新", new CMNSUpdateTagListener() {
    @Override
    public void onUpdateTag(final int errorCode) {
		Log.d(TAG, "onDelTag: " + errorCode);
    }
});
```



#### 消息上行

描述：上传消息到应用对用的appKey的metaq上，此接口适用于不关注成功性的接口，比如上报位置信息等（CMNS底层也会多次重传，尽量保证上传成功率，只是没有成功与否的返回）。

接口原型：

```java
/**
 * @param tag String 上行消息的tag，服务端用来过滤
 * @param msg String 上行的消息
 */
void sendMessage(String tag, String msg);
```

调用示例：

```java
CMNSClient.getInstance().sendMessage("place", "在杭州");
```



#### 消息上行

描述：上传消息到应用对用的appKey的metaq上，此接口会返回相关错误码。

接口原型：

```java
/**
 * @param tag String 上行消息的tag，服务端做过滤消息用
 * @param msg String 上行的消息
 * @param listener CMNSSendMessageListener 上行消息的回调
 */
void sendMessageWithReply(String tag, String msg, CMNSSendMessageListener listener);
```

接口需要的相关类与方法如下：

```java
interface CMNSSendMessageListener {
  	/** 上行消息回调
     * @param errorCode int 上行消息错误码，详见CMNSErrorCode.java
     */
    void onReply(int errorCode);
}
```

调用示例：

```java
CMNSClient.getInstance().sendMessageWithReply("place", "在杭州", new CMNSSendMessageListener() {
    @Override
    public void onReply(final int errorCode) {
		Log.d(TAG, "onSendMessage: " + errorCode);
    }
});
```



# 附：

## 常见错误码

```java
// 成功
public static final int ERROR_OK 				 =  0;
// 网络错误
public static final int ERROR_NETWORK_ERROR       =  -1000;
// 返回的消息内容错误
public static final int ERROR_BAD_PARA            =  -999;
// 服务端返回了空的内容
public static final int ERROR_SERVER_RETURN_EMPTY =  -997;
// 请求被强制取消，一般是设备证书问题导致，比如系统时间戳不对等
public static final int ERROR_CANCELLED           =  -996;
// http状态码错误，比如404、500等。
public static final int ERROR_RESPONSE_CODE_ERROR =  -995;

// 4xxxx为本地运行过程中出现的错误
// CMNS系统通道服务没有初始化
public static final int ERROR_SERVICE_IS_NOT_INITIALIZED      = 41002;
// CMNS系统通道没有建联
public static final int ERROR_SYSTEM_SERVICE_IS_NOT_CONNECTED = 41003;
// CMNS系统通道不可用
public static final int ERROR_SYSTEM_SERVICE_IS_NOT_AVALIABLE = 41004;
// CMNSSDK通道不可用
public static final int ERROR_SDK_SERVICE_IS_NOT_AVALIABLE    = 41005;
// 安全保镖初始化失败
public static final int ERROR_SECURITYBOX_INITIALIZE_FAILED   = 41006;
// 安全保镖获取appKey失败
public static final int ERROR_SECURITYBOX_GETAPPKEY_ERROR     = 41007;
// 调用CMNS SDK Service方法错误
public static final int ERROR_UNEXPECT_RUN_ERROR              = 41008;
// 本地不存在ys_p_1111文件，可以增加ys_p_1111文件，也可以等待后台wifi下载
public static final int ERROR_NO_FULL_PACKAGE                 = 41009;
// 本地版本过旧，升级导致接口不匹配
public static final int ERROR_NO_SUCH_API                     = 41010;
// CMNS SDK Service已经关闭，碰到此错误码，可重试调用接口，等到新的Service启动
public static final int ERROR_SERVICE_SHUTDOWN                = 41011;

// 700xx为建联过程中，服务端返回的错误码
// 账号Token过期
public static final int ERROR_NOT_AUTHORIZED_EXPIRED         = 70005;
// 账号Token非法
public static final int ERROR_NOT_AUTHORIZED_ILLEGAL         = 70006;
// 账号中心异常
public static final int ERROR_ACCOUNT_CENTER_ERR             = 70007;
// 账号中心未配置
public static final int ERROR_NO_ACCOUNT_CENTER_FOR_APPKEY   = 70008;
// IMEI或者UUID重复
public static final int ERROR_DUPLICATE_IMEI_OR_UUID         = 70009;
// SID 中心异常
public static final int ERROR_SID_CENTER_ERR                 = 70010;
// IMIE非法
public static final int ERROR_CLIENTID_IMEI_ILLEGAL          = 70011;
// CMNS ClientID为空
public static final int ERROR_CLIENTID_ISNULL                = 70013;
// CMNS Password为空
public static final int ERROR_PASSWORD_ISNULL                = 70014;
// CMNS UserName为空
public static final int ERROR_USERNAME_ISNULL                = 70015;
// CMNS UserName非法
public static final int ERROR_USERNAME_ILLEGAL               = 70016;
// CMNS UserName长度非法
public static final int ERROR_USERNAME_LENGTH_ILLEGAL        = 70017;
// YunOS UUID非法
public static final int ERROR_UUID_ILLEGAL                   = 70018;
// YunOS UUID中心异常
public static final int ERROR_UUID_CENTER_ERR                = 70019;
// 应用appKey非法
public static final int ERROR_APPKEY_ILLEGAL                 = 70020;
// 应用secret不存在，一般是安全图片问题
public static final int ERROR_SECRET_NOT_EXIST               = 70030;
// 本地时间戳不正确
public static final int ERROR_SIGN_TIMER_ILLEGAL             = 70031;
// 应用签名不对，一般是安全图片问题
public static final int ERROR_SIGN_ILLEGAL                   = 70032;

// 800xx为CMNS相关接口调用服务端返回的错误码
// 无效json
public static final int ERROR_INVALID_JSON         = 80001;
// 应用appKey错误
public static final int ERROR_APPKEY_ERROR         = 80010;
// 应用secret非法，一般是安全图片问题
public static final int ERROR_SECRET_ILLEGAL       = 80011;
// 应用无上行消息权限，请到CMNS申请权限
public static final int ERROR_NO_UPLOAD_PERMISSION = 80012;
// 上行消息到指定应用的appKey非法
public static final int ERROR_PAPPKEY_ILLEGAL      = 80013;
// 上行消息到指定应用的appKey无效
public static final int ERROR_PAPPKEY_INVALID      = 80014;
// 上行消息本地时间戳不正确
public static final int ERROR_TIMESTAMP_ILLEGAL    = 80020;
// 标签长度超过45个字符
public static final int ERROR_TAG_LENGTH_ILLEGAL   = 80030;
// 当前设备设置的标签总数超过了10个
public static final int ERROR_TAG_COUNT_ILLEGAL    = 80031;
```

## Demo下载

[CMNS SDK Demo下载地址](http://osfota.cn-hangzhou.oss.aliyun-inc.com/pack/2017-02-09/1486630630001_894/CMNSDemo.zip)