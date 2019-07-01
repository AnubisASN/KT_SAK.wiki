# ePicker

 *说明： 图片选择器框架
 * @调用方法：eImageStart()
 * @param activity: Application；应用程序
 * @param REQUEST_CODE: Int=0x000111；成功回调代码
 * @param Type: Int = PhoenixOption.TYPE_PICK_MEDIA；显示类型（TYPE_PICK_MEDIA or TYPE_TAKE_PICTURE or 
    TYPE_BROWSER_PICTURE）
 * @param phoenix: PhoenixOption = Phoenix.with();默认初始化与主动初始化
 * @return: void

### 图片选择器调用：ePicker.eImageStart(activity: Activity,  REQUEST_CODE: Int = 0x000111,Type: Int = PhoenixOption.TYPE_PICK_MEDIA, phoenix: PhoenixOption = Phoenix.with())



 *说明： 文件选择器
 * @调用方法：eFileStart()
 * @param activity: Activity；界面活动
 * @param REQUEST_CODE: Int=FilePickerManager.REQUEST_CODE；成功回调代码
 * @param filePicker: FilePickerConfig = FilePickerManager.from(activity)；默认初始化与主动初始化
 * @return: void

###  文件选择器调用：ePicker.eFileStart(activity: Activity, REQUEST_CODE: Int = FilePickerManager.REQUEST_CODE, filePicker: FilePickerConfig = FilePickerManager.from(activity))



 *说明：选择器结果回调
 * @调用方法：eResult()
 * @param activity: Activity；界面活动
 * @param requestCode: Int；请求回调代码
 * @param resultCode: Int；结果回调代码
 * @param data: Intent;回调数据
 * @return: List<Any>

### 选择器结果回调：ePicker.eResult(activity: Activity, requestCode: Int, resultCode: Int, data: Intent?) = if (resultCode === Activity.RESULT_OK)




