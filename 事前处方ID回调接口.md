#### 函数名：<code>callBackCfId</code>
##### 使用场景
> 事前医生工作站保存处方后，在调用药事警示接口后调用此接口
##### 原因
> 点击保存时传给药事的数据中没有包含真实的处方ID（事后His_eng_cf中的id、his_eng_order中的id），需要通过此回调函数把真实处方ID传给药事保存，通过该id与事后关联

##### 输入参数

参数名|参数类型|参数说明
|-|-|-|
服务地址|字符串|"请求地址如http://***.***.***.***:8080/hpms/callBackCfid IP地址按医院实际布署状况进行替换. "
presNo|字符串|事情Xml中的presNo
cfId|字符串|真实的处方id（与his_eng_cf、his_eng_order中的id一样）

##### 调用方式

<code>http://***.***.***.***:8080/hpms/callBackCfId?presNo=001&cfId=A001</code>