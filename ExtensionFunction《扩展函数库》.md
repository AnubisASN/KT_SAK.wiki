## Toast
ShowTip(str: Any, i: Int = Toast.LENGTH_SHORT)

##Log日志，自动填加类名
eLog()
eLogE()

##SharedPreferences文件存储操作
### 系统数据文件存储扩展
eSetSystemSharedPreferences（key: Any, value: Any）
### 系统数据文件读取扩展
eGetSystemSharedPreferences（key：String，value: Any = ""）

## Json解析扩展
eJson{
eGetJsonObject(json: String, resultKey: String)
}

##App程序扩展类
eApp{
###广播监听开机自启
BroadcastReceiver.eSetAutoBoot(myApplication: Application, context: Context, intent: Intent, className: Any? = null)
###本地应用遍历
eGetLocalApps(context: Context):List<ResolvelInfo>
###获取APP包名
eGetLocalAppsPackageName(context: Context, appName: String):String
###APP重启
eAppRestart(activity: Activity)
###App运行判断
eIsAppRunning(context: Context,packageName: String):Boolean
 ###Activity运行判断
eActivityWhetherWorked(context: Context,className: String): Boolean
###获取当前显示的Activity
eGetShowActivity(context: Context):ComponentName
###判断Activity是否存在任务栈里面
eIsExistMainActivity(context: Context,activity: Class<*>):Boolean
###服务运行判断 
eServiceWhetherWorked(context: Context,className: String): Boolean 
###软件安装判断
 eIsAppInstall(packageName: String, mContext: Context): Boolean 
}

##正则扩展类
eRegular{
###获取数字
eGetNumber(str: String): Int
###IP格式判断
eIsIP(ip: String): Boolean
###电话格式判断
eIsPhoneNumber(number: String): Boolean 
###邮编格式判断
eIsZipNO(zipCode: String): Boolean 
###邮箱格式判断
 eIsEmail(email: String): Boolean 
}

###时间扩展类
eTime{
##获取时间差
eGetTimeDifference(nowDate: Date, endDate: Date, type: String = "hour"): Long
##获取当前星期
eGetCurrentWeek()
###获取当前时间 
eGetCurrentTime(format: String = "yyyy-MM-dd HH:mm:ss"):String
###获取时间戳转格式时间
 eGetCuoFormatTime(dateCuo: Long, format: String = "yyyy-MM-dd HH:mm:ss"):String
}

##    Android运行linux命令
eShell{
### 判断是否有Root权限
@return: Boolean 
fun eHaveRoot ()    

### 判执行命令并且输出结果
@param shell:String
@return: String 
fun eExecShell  (shell:String) 

### 执行命令但不关注结果输出
@param shell:String
@return: Int 
fun eExecShellSilent  (shell:String) 
}