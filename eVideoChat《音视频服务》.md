# eVideoChat

### 调用方法：        val intent = Intent(this@MainActivity, eVideoChat::class.java)
###                      intent.putExtra("ChannelName", MSG)
###                       startActivity(intent)

 * 说明：音视频封装开发库
 * @param ChannelName ：String；频道
 * eVideoChat.getInit()：eVideoChat；获取单例


### 权限检测：checkSelfPermission()


### 本地视频关闭：onLocalVideoMuteClicked（）


### 本地声音关闭：onLocalAudioMuteClicked（）

### 相机切换：onSwitchCameraClicked（）

### 挂断关闭：onEncCallClicked（）

