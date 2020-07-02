# eFTPUI

##  在自定义Application中初始化：
moduleData.mAPP = mInit
##  在自定义Application中初始化参数设置：
moduleData.setParam(‘端口号’,‘FTP用户名’,‘FTP密码’,‘根目录’)




### 自动开启FTP服务
startActivity(Intent(this@MainActivity, eFTPUI::class.java))