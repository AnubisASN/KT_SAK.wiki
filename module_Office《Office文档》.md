# eExportExcel
# 类说明：Excel生成导出

### 调用：eExportExcel(mAcitvity:Activity, mTitle:Array<String>, mDatas:MutableList<Any>,pathName:String,fileName: String,sheetName: String )


 * 类说明：Excel表封装开发库
 * @初始化方法：eExportExcel()
 * @param mAcitvity: Activity；活动
 * @param mTitle: Array<String>；标题名
 * @param mDatas: MutableList<Any>；数据
 * @param pathName:String = "Record";存储文件夹名
 * @param fileName: String = "记录"；文件名
 * @param sheetName: String = "记录";表内标题


## **注意:在导出信息实体类中添加 getData()  方法**
getData（）：String[] 
ps:可以动态控制数据输入顺序