=  module_Skin  基于Android-Skin的封装（添加外部包换肤）

==Application Skin 初始化 SkinCompatManager.init(this).loadSkin()

 *说明：内部资源换肤
 * @调用方法：eLoadSkin()
 * @param skinName: String；皮肤包名
 * @param listener: SkinCompatManager.SkinLoaderListener? = null； 状态监听器

===  内部资源换肤：eLoadSkin(skinName: String, listener: SkinCompatManager.SkinLoaderListener? = null)


 *说明：外部资源换肤
 * @调用方法：eLoadSkinExtend()
 * @param context: Context；上下文
 * @param filePath: String；外部资源绝对路基
 * @param listener: SkinCompatManager.SkinLoaderListener? = null； 状态监听器

===  外部资源换肤：eLoadSkinExtend(context: Context,filePath: String,listener: SkinCompatManager.SkinLoaderListener? = null)

===  恢复应用默认皮肤：eDefaultTheme()

===  获取所有皮肤：eGetSkins(context: Context):Array<File>?