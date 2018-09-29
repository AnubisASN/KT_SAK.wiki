# eGreenDao

# GreenDao数据库操作
        dependencies {
        classpath 'org.greenrobot:greendao-gradle-plugin:3.2.2' // add plugin
    }

    apply plugin: 'org.greenrobot.greendao' // apply plugin
    implementation 'org.greenrobot:greendao:3.2.2' // add library

### 初始化：eOperationDao(context: Context, val greenDaoClassName: String = "com.anubis.modlue_greendao.Gen", DB_NAME: String = "DB_NAME")


 *类说明：数据库反射加载二次封装操作
 *  @初始化方法：getInit()
 * @param context: Context；上下文
 * @param greenDaoClassName: String；greenDao路径名
 * @param DB_NAME：String；数据库名

## 单条插入 @param any：Any;实体类
eOperationDao（this）.insertUser(any)：Boolean

## 多条插入 @param anyList： List<Any>;实体类列表
eOperationDao（this）.insertUser(anyList)：Boolean

## 修改一条数据 @param any：Any;实体类
eOperationDao（this）.updateUser(any)：Boolean

## 删除单条记录 @param any：Any;实体类
eOperationDao（this）.deleteUser(any)：Boolean

## 删除所有记录 @param any：Any;实体类
eOperationDao（this）.deleteAll(any)：Boolean

## 查询所有记录 @param any：Any;实体类
eOperationDao（this）.queryAllUser(any)： List<Any>

## 根据主键id查询记录
 @param any：Any;实体类
 @param key:Long；主键ID
eOperationDao（this）.queryUserById(key: Long，any)：Any


## 使用native sql进行查询操作
 @param any：Any;实体类
 @param sql: String；sql命令
 @param conditions: Array<String>；条件
eOperationDao（this）.queryUserByNativeSql(sql: String, conditions: Array<String>，any)：List<Any>

## 关闭数据库连接
eOperationDao（this）.closeConnection( ) 