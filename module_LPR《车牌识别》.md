=  eLPR  基于openCV的车牌识别

# 配置说明：
## 1.导入Module，替换模块build apply的 application 与 library
## 2.配置项目 properties 的NDK路径
## 3.跟据自己的开发平台，设置模块 build.gradle第18行代码是否要注释.


 *说明： 
 * @调用方法：eLPRIdentify()
 * @param any:Any Bitmap OR FilePath；源
 * @param isCleanBitmap: Boolean = true；是否清理
 * @param:resultBlock: (String?) -> Unit； 识别结果回调块
 

===  开始识别：eLPRIdentify(filePath: String, isCleanBitmap: Boolean = true, resultBlock: (String?) -> Unit)


*说明：  
 * @释放方法：eCleanRecognizer()

*说明： 默认界面 eLPRActivity
 * @释放方法：CAMERAID_CODE  相机ID  

