##  eXpath
##  类说明：XML解析库

    /**
     * eEvaluate 评估方法（执行）
     * @param expression：String;xpath 语法
     * @param url：String; 网络地址
     * @param iResult：IResulr；结果回调
     * @param isCorrect:Boolean=false ;是否格式修正
     * @param returnType:QNmae=XPathConstants.NODESET; 结果类型
     */
### fun eEvaluate(expression: String, url: String, iResult: IResulr, isCorrect: Boolean = false, returnType: QName = XPathConstants.NODESET)


    /**
     * eEvaluate 评估方法
     * @param XX；XX
     * @param inputSource：InputSource; 输入流
     * @param XX：XX
     */
###  fun eEvaluate(expression: String, inputSource: InputSource, iResult: IResulr, isCorrect: Boolean = false, returnType: QName = XPathConstants.NODESET)


    /**
     * eCorrect 修正方法
     * @param file：File; 待修正文件
     * @param e：XPathExpressionException；节点格式错误
     * @return File?; 输出文件
     */
### fun eCorrect(file: File, e: XPathExpressionException): File?


    /**
     * @oen eCorrect 修正方法（可重写）
     * @param strHT：String; 待修正字符内容
     * @param e：XPathExpressionException；节点格式错误
     * @param pointerIndex；Int；修正内容指针
     * @return String?; 输出字符内容
     */
### open fun eCorrect(strHT: String, e: XPathExpressionException, pointerIndex: Int = 0): String?


    /**
     * eParsing 解析方法（可重写）
     * @param expression：String;xpath 语法
     * @param inputSource：InputSource; 输入流
     * @param iResult：IResulr；结果回调
     * @param isCorrect:Boolean=false ;是否格式修正
     * @param returnType:QNmae=XPathConstants.NODESET; 结果类型
     * @return ArrayList<String>?；解析内容
     */
### open fun eParsing(expression: String, inputSource: InputSource, iResult: IResulr, isCorrect: Boolean = false, returnType: QName = XPathConstants.NODESET): ArrayList<String>?


    /**
     * IResulr 结果回调
     */
### interface IResulr