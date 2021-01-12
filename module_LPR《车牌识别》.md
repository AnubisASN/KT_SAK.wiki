=  eLPR  基于openCV的车牌识别

 *说明： 
 * @调用方法：eLPRIdentify()
 * @param any:Any Bitmap OR FilePath；源
 * @param isCleanBitmap: Boolean = true；是否清理
 * @param:resultBlock: (String?) -> Unit； 识别结果回调块
 

===  开始识别：eLPRIdentify(filePath: String, isCleanBitmap: Boolean = true, resultBlock: (String?) -> Unit)


*说明：  
 * @释放方法：eCleanRecognizer()