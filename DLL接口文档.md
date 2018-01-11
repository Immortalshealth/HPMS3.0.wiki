### 1. DLL接口
> DLL接口描述

| 接口方式 | DLL方式
| - | - |
| 接口文件 | hisInfoPost.dll

#### 1.1 药品说明书调用
> 函数名称：runGetPrescription()

###### 使用场景:
- 门诊/住院医生工作站
- 门诊/住院药房/静配中心

###### 输入参数

| 参数名 | 参数类型 | 参数说明
|-|-|-|
| 服务地址 | 字符串 | 请求地址如http://***.***.***.***:8080/hpms/engine
| Id | 字符串 | 药品ID号(医院药品目录中的唯一ID)

###### 输出参数

|参数类型|附加说明
|-|-|
|无|此函数没有返回值,具体见输出xml实例,请开发人员定义没有返回值的函数

###### WEB方式调用
> 地址: http://***.***.***.***:8080/hpms/getHisSms?ypmcid=0000000066 
<u>记住WEB方式调用ID,不要加引号</u>

###### DLL方式调用
> 地址: http://***.***.***.***:8080/hpms

```pascal
If Len(ip_addr) <> 0 Then
Dim strGetInfo As String
strGetInfo = runGetPrescription(http://***.***.***.***:8080/hpms/engine, Trim(Y00000000066))
strGetInfo = runGetPrescription(http://***.***.***.***:8080/hpms/engine, Trim(xml))
    DoEvents
Else
   MsgBox "合理用药主机设置错误", vbInformation, "系统提示"
   Exit Sub
End If
```
--------------------------------
#### 1.2 处方/医嘱开处及药房审核
> 函数名称：runxxxxx(ip,xml)
###### 使用场景:
- 门诊处方保存发送
- 门诊发药
- 住院药嘱保存发送
- 药嘱发药

###### 输入参数

| 参数名 | 参数类型 | 参数说明
|-|-|-|
|服务地址	|字符串|"请求地址如http://***.***.***.***:8080/hpms/engine IP地址按医院实际布署状况进行替换.建议HIS在开发时把此配置写在配置文件里或系统配置项中,保证重新发布的自由配置 "
|Xml|字符串|见处方保存输入xml定义

###### 输出参数
|参数类型|附加说明
|-|-|
|字符串|"见输出xml实例<br/><b>注意：在输出XML里有等级(severity)为8的警示时表示存在医院禁止发生的事件，HIS对当前处方不能进行保存。"
> <b>说明:DLL 为导入模式,不是引用模式
-----------------------------------
#### 1.3 中心药房/静配中心警示信息调用
> 函数名称：runAlertMessageInfo

###### 输入参数

| 参数名 | 参数类型 | 参数说明
|-|-|-|
|服务地址|字符串|请求地址如“http://***.***.***.***:8080/hpms/engine”
|Ids|字符串|医嘱明细id值，多个以英文“|”隔开

###### 输出参数
|参数类型|附加说明
|-|-|
|字符串|"见输出xml实例<br/><b>注意：在输出XML里有等级(severity)为8的警示时表示存在医院禁止发生的事件，HIS对当前处方不能进行保存。"

###### 输出参数
```xml
<root>
	<message>
		<infos>
	<info>
		<detailId>医嘱ID</detailId>
		<drug>药品id<drug>
		<drugName>药品名称<drugName>
		<severity>警示等级<severity>
		<coDetailId>合用医嘱id(若有合用问题的医嘱id值)<coDetailId>
	</info>
<info>
		…(多个错误将以多个info节点返回)
	</info>
</infos>
	</message>
</root>
```
---------------------------

### 2. DLL接口参数定义
#### 1.2 xml定义--处方和医嘱的开具,审核及发药
```xml
<root>
<type>prescription</type>  	<!-- type缺省这一行标签可以不写，缺省为处方传输--!>
<pharPres>1</pharPres>  	<!--药房或静配中心专用标签，1表示只显示警示框中关闭按钮，并不增加显示‘继续保存’和‘返回修改’,此标签没有0值,如果不是药房,则不加此标签,门诊和住院医生工作站些标签可以不加--!>
	<patient>
<detailID>医嘱ID</detailID> 
		<departID>科室ID(门急诊时传入, 住院医嘱时可不传)</departID>
		<department>科室(门急诊时传入, 住院医嘱时可不传)</department>
		<bedNo>住院床号(住院医嘱时传入,门急诊时可不传)</bedNo>
		<presType>处方类型(住院可不传入)</presType>
		<presSource>来源(门诊/急诊/住院)</presSource>
		<presDatetime>处方时间(住院为医院保存医院时间)</presDatetime>
		<payType>付款类型</payType>
		<patientNo>病人号(需要病人唯一标识)</patientNo>
<presNo>处方号(门诊传处方号,如没有处方号传:M+时间戳)/医嘱号(住院时只传入Z0)</presNo>
		<name>姓名</name>
		<diagnose>诊断(多个诊数据用|分开)</diagnose>
		<address>地址</address>
		<phoneNo>电话</phoneNo>
<IDCard>身份证号码</IDCard>
<age>年龄(带单位)</age>
		<sex>性别</sex>
		<height>身高</height>
		<weight>体重</weight>
<birthWeight>出生时体重</birthWeight>
		<ccr>内生肌酐清除率</ccr>
		<allergyList>过敏药品列表</allergyList>
		<pregnancy>是否怀孕(true|false )</pregnancy>
		<timeOfPreg>孕期</timeOfPreg>
		<breastFeeding>是否哺乳(true|false)</breastFeeding>
		<dialysis>是否透析(true|false)</dialysis>
		<proxName>代办人姓名</proxName>
		<proxIDCard>代办人身份证号码</proxIDCard>
		<docID>医生工号(门急诊时传入, 住院医嘱时可不传)</DocID>
				<!—- 注意:住院医嘱时,此处医生信信为主治/管床的医生信息 --!>
		<docName>医生姓名(门急诊时传入,住院医嘱时可不传)</docName>
				<!—- 注意:住院医嘱时,此处医生信信为当前开/医嘱的医生信息 --!>
		<docTitle>医生职称(门急诊时传入, 住院医嘱时可不传)</docTitle>
				<!—- 注意:住院医嘱此处医生信处为当前开/医嘱的医生信息 --!>
<pharmChkId>审核药师工号</pharmChkId>
<pharmDelvId>发药药师工号</pharmDelvId >
<pharmChkName>审核药师名称</pharmChkName>
<pharmDelvName>发药药师名称</pharmDelvName>
<pharmDelvTitle>发药药师职称</pharmDelvName>
<totalAmount>处方总额(包括药品金额)</totalAmount>
<scr>血肌酐浓度</scr>
<alt>丙氨酸转氨酶</alt>
<ast>天门冬氨酸转氨酶</ast>
<bsa>bsa</bsa>
<drugSensivity>菌检</drugSensivity>
<comment>处方备注项</comment>
	</patient>
<operations>
		<operation>
			  <operationCode>手术代码</operationCode>
<operationName>手术名称</operationName>
<operationStartTime>手术开始时间</operationStartTime>
<operationEndTime>手术结束时间</operationEndTime>
<incisionType>切口类型</incisionType>
<incisionStatus>切口愈合状况</incisionStatus>
<inplant>是否有植入物</inplant>
		</operation>
<operation>
……………………………. 
</operation>
</operations>
	<prescriptions>
		<prescription>
			<id>唯一标识</id>
			<drug>药品ID</drug>
			<drugName>药品名称</drugName>
			<regName>商品名</regName>
			<specification>规格</specification>
			<package>包装</package>
			<quantity>数量</quantity>
			<packUnit>销售单位</packUnit>
			<unitPrice>单价</unitPrice>
			<amount>金额</amount>
			<groupNo>组号</groupNo>
			<firstUse>首剂使用</firstUse>
			<prepForm>剂型</prepForm>
			<adminRoute>给药途径</adminRoute>
			<adminArea>给药部位</adminArea>
			<adminFrequency>给药频率</adminFrequency>
			<adminDose>给药剂量</adminDose>
			<adminMethod>给药时机</adminMethod>
			<continueDays>使用天数(持续使用天数)</continueDays>
<type>类型（临时/长期/带药医嘱,住院医嘱时传入,门诊或药房可不传入</type> 
			<adminGoal>给药目的</adminGoal>
<docID>医生工号(住院医嘱时传入,门急诊时可不传)</DocID>
						<!—- 注意:此处医生信息为当前开处方/医嘱的医生信息 --!>
			<docName>医生姓名(住院医嘱时传入,门急诊时可不传)</docName>
						<!—- 注意:此处医生信息为当前开处方/医嘱的医生信息 --!>
			<docTitle>医生职称(住院医嘱时传入,门急诊时可不传)</docTitle>
						<!—- 注意:此处医生信息为当前开处方/医嘱的医生信息 --!>
			<departID>科室ID</departID>
			<department>科室名称(住院医嘱时传入,门急诊时可不传<department>
			<nurseName>护士</nurseName>
			<startTime>开始时间(必填)</startTime>
			<endTime>结束时间(必填)</endTime>
<comment>药嘱说明</comment>
<continueDays>用药持续时间</continueDays>
<hosUsedQuantity>及时药品全院使用量</hosUsedQuantity>
<departUsedQuantity>及时药品科室使用量<departUsedQuantity>
<docUsedQuantity>及时药品医生使用量<docUsedQuantity>
		</prescription>
		<prescription>
多个药品时传多个prescription标签
</prescription>
	</prescriptions>
</root>
```
<b>注意：
> 1. <presNo>处方/医嘱号</presNo> 住院传入“Z0” (注意这个是数字0不是字母O),没有生成处方号可传M+时间戳
> 2. 明细传入当天有效药物医嘱。包括当天开具的临时,长期医嘱以及之前开具的且未停用的长期医嘱。
> 3. 皮试的处方明细/药嘱不需要传入。
> 4. <height>身高</height>、<weight>体重</weight>这两个节点在传入的时候，如果有数据，请带单位传入；如果没有数据，请传’’值，不要传入数值0或者null。
> 5. <pharPres>1</pharPres> 药房、静配中心加上，表示只显示关闭按钮，不加显示‘继续保存’和‘返回修改’
> 6. 如果没有数值的数据，传入时请传’’值，不要传入数值0或者null。
> 7. 传入的是药品的信息,如耗材数据就不必传入
