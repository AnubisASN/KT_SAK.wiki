# eVideoChatUI  提供默认界面

### 调用方法：        val intent = Intent(this@MainActivity, eVideoChatUI::class.java)
###                      intent.putExtra("ChannelName", MSG)
###                       startActivity(intent)

### 消息回调类型:
 * val HANDLER_FAILURE_CODE = -1  //连接失败
 * val HANDLER_ERROR_CODE = -2   //连接错误
 * val HANDLER_CLOSE_CODE = 0     //关闭连接
 * val HANDLER_CONNECT_CODE = 1  //连接成功

# eVideoChat  封装库
 * 说明：音视频封装开发库
 * @param context ：Context；上下文
 * @param localContainer ：FrameLayout；本地图像控件
 * @param remoteContainer ：FrameLayout；远程图像控件
 * @param appID ：String? = mAppID ; 程序ID
 * @param channelName: String? = mChannelName ; 通道名
 * @param handler: Handler? = null;回调消息

 init(context: Context, localContainer: FrameLayout, remoteContainer: FrameLayout, appID: String? = mAppID, channelName: String? = mChannelName, handler: Handler? = null)



### 本地视频暂停：onVideoPause(iv: ImageView, localContainer: FrameLayout = mLocalContainer!!)


### 本地声音暂停：onAudioPause(iv: ImageView)

### 相机切换：onSwitchCamera()

### 挂断关闭：onVideoClose()

