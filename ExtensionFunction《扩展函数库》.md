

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