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
#### 2.1 xml定义--处方和医嘱的开具,审核及发药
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
----------------------------
#### 2.2 xml实例--处方/医嘱数据组织输入
```xml
<root>
<pharPres>1</pharPres>
<!--药房、静配中心加上，1表示只显示警示框中关闭按钮，不加显示按钮‘继续保存’和‘返回修改’,此标签没有0值只有1值,如果不是药房,则不加此标签--!>
	<patient>
		<departID>306543</departID>
		<department>消化科</department>
		<bedNo>+5</bedNo>
		<presType>普通处方</presType>
		<presSource>门诊</presSource>
		<presDatetime>2010-05-12 14:00:00</presDatetime>
		<payType>省级医保</payType>
		<patientNo>2034034</patientNo>
		<presNo>2349385</presNo>
		<name>王阿毛</name>
		<diagnose>萎缩性胃炎</diagnose>
		<address>朝晖四区8-2-303</address>
		<IDCard>330104197710121234</IDCard>
		<phoneNo>057188328824</phoneNo>
		<age>20岁</age>
		<sex>M</sex>
		<height>170cm</height>
		<weight>60Kg</weight>
		<birthWeight>3000g</birthWeight>
		<ccr>0.0</ccr>
		<allergyList>头孢呋辛</allergyList>
		<pregnancy>false</pregnancy>
		<timeOfPreg>0</timeOfPreg>
		<breastFeeding>false</breastFeeding>
		<dialysis>false</dialysis>
		<proxName>张三</proxName>
		<proxIDCard>330205196608031025</proxIDCard>
		<docID>8076</DocID>
		<docName>钱多</docName>
		<docTitle>医生职称</docTitle>
<pharmChkId>10001</pharmChkId>
<pharmDelvId>10001</pharmDelvId >
<pharmChkName>王药师</pharmChkName>
<pharmDelvName>王药师</pharmDelvName>
		<totalAmount>36.50</totalAmount>
<incisionType>I</incisionType>
<scr>20</scr>
<alt>20</alt>
<ast>20</ast>
<bsa>bsa</bsa>
<drugSensivity>true</drugSensivity>
	</patient>
	<operations>
		<operation>
				<operationCode>手术代码</operationCode>
<operationName>手术名称</operationName>
<operationStartTime>2010-05-12 14:00:00</operationStartTime>
<operationEndTime>2010-05-12 16:00:00</operationEndTime>
<incisionType>I</incisionType>
<incisionStatus>甲</incisionStatus>
<inplant>false</inplant>
		</operation>
<operations>
	<prescriptions>
		<prescription>
<detailID>医嘱ID</detailID>
			<drug>1033</drug>
			<drugName>铝碳酸镁</drugName>
			<regName>达喜</regName>
			<specification>0.5</specification>
			<package>20</package>
			<quantity>2</quantity>
			<packUnit>盒</packUnit>
			<unitPrice>23.60</unitPrice>
			<amount>47.20</amount>
			<groupNo>1</groupNo>
			<firstUse>false</firstUse>
			<prepForm>片剂</prepForm>
			<adminRoute>口服</adminRoute>
			<adminArea></adminArea>
			<adminFrequency>3次/天</adminFrequency>
			<adminDose>0.5g</adminDose>
			<adminMethod>空腹</adminMethod>
			<type>医嘱类型，如：临时/长期</type>
			<adminGoal>预防</adminGoal>
<continueDays>7天</continueDays> 
<docID>8076</DocID>
			<docName>钱多</docName>
			<docTitle>医生职称</docTitle>
			<departID>306543</departID>
			<department>消化科</department>
			<nurseName>王护士</nurseName>
			<startTime>2012-10-01 09:09:01</startTime>
			<endTime>2012-10-10 09:09:01</endTime>
<detailID>医嘱ID<detailID>
<comment>药嘱说明</comment>
<continueDays>3(用药天数)</continueDays>
<!--hosUsedQuantity>及时药品全院使用量<!--/hosUsedQuantity>
<!--departUsedQuantity>及时药品科室使用量<!--departUsedQuantity>
<!--docUsedQuantity>及时药品医生使用量<!--docUsedQuantity>
		</prescription>
	</prescriptions>
</root>
```
<b>说明：
> <!--hosUsedQuantity>及时药品全院使用量<!--/hosUsedQuantity><br/>
> <!--departUsedQuantity>及时药品科室使用量<!--departUsedQuantity><br/>
> <!--docUsedQuantity>及时药品医生使用量<!--docUsedQuantity><br/>
> 标准版不加些字段
----------------------------
#### 2.3 删除处方接口XML例子
> 和输入实例一致,在传入的XML里没有明细记录的处方里,即有处方头没有处方明细, <prescriptions></prescriptions> 没有数据,且对应的 < presNo > 处方号的处方将被删除

```xml
<root>
	<patient>
		<departID>306543</departID>
		<department>消化科</department>
		<bedNo>+5</bedNo>
		<presType>普通处方</presType>
		<presSource>门诊</presSource>
		<presDatetime>2010-05-12 14:00:00</presDatetime>
		<payType>省级医保</payType>
		<patientNo>2034034</patientNo>
		<presNo>2349385</presNo>
		<name>王阿毛</name>
		<diagnose>萎缩性胃炎</diagnose>
		<address>朝晖四区8-2-303</address>
		<IDCard>330104197710121234</IDCard>
		<phoneNo>057188328824</phoneNo>
		<age>20岁</age>
		<sex>M</sex>
		<height>170cm</height>
		<weight>60Kg</weight>
		<birthWeight>3000g</birthWeight>
		<ccr>0.0</ccr>
		<allergyList>头孢呋辛</allergyList>
		<pregnancy>false</pregnancy>
		<timeOfPreg>0</timeOfPreg>
		<breastFeeding>false</breastFeeding>
		<dialysis>false</dialysis>
		<proxName>张三</proxName>
		<proxIDCard>330205196608031025</proxIDCard>
		<docID>8076</DocID>
		<docName>钱多</docName>
		<docTitle>医生职称</docTitle>
<pharmChkId>10001</pharmChkId>
<pharmDelvId>10001</pharmDelvId >
<pharmChkName>王药师</pharmChkName>
<pharmDelvName>王药师</pharmDelvName>
		<totalAmount>36.50</totalAmount>
<incisionType>I</incisionType>
<scr>20</scr>
<alt>20</alt>
<ast>20</ast>
<bsa>bsa</bsa>
<drugSensivity>true</drugSensivity>
	</patient>
	<prescriptions>
		<prescription>
</prescription>
	</prescriptions>
</root>
```
----------------------------
#### 2.4 输入标签说明及注意事项
|标签名称|标签描述|值限制[正则表达式]|例
|-|-|-|-|
|<pharPres>1</pharPres>|药房、静配中心加上，表示只显示关闭按钮，不加显示‘继续保存’和‘返回修改’
|<patient>|病人基本信息|字符串	
|<departID>|科室编号|整数
|<department>|科室名称|字符串
|<bedNo>	|住院病人床号|字符串(门诊不传)
|<presSource>|来源|门诊\|急诊\|住院\|…
|<presDatetime>|处方时间|Datetime YYYY-MM-DD HH:MM:SS格式，少于两位补0,住院的时候要注意,处方时间要为HIS点保存提交的具体时间
|<payType>|费别|自费\|市级医保等
|<patientNo>|门诊号/住院号|字符串(就诊卡号,医保号)
|<presNo>|处方/医嘱号|字符串(门诊M+毫秒，当前时间减去1970年1月1号的毫秒数;住院Z0+病人号+年月日的长日期格式)
|<name>|病人姓名|字符串
|<diagnose>|诊断|字符串，多个以\|分隔
|<address>|病人地址|字符串
|<IDCard>|身份证号码|字符串
|<phoneNo>|联系电话|字符串
|<age>|\|年龄|[0-9|\\.]+[岁\|月\|天],20岁(没有单位时默认为岁，新生儿需用天做单位)
|<sex>|性别|M\|F\|男\|女			
|<height>|身高|[0-9|\\.]+[m|cm]|1.74m
|<weight>|体重\[0-9|\\.]+[mg\|g\|kg]|60kg
|<birthWeight>|出生时体重|[0-9\|\\.]+[mg\|g\|kg]|3075g
|<ccr>|内生肌酐清除率|数值|10.2
|<allergyList>|过敏药品列表|字符串,多个药以\|分隔|需传药品名）
|<pregnancy>|是否怀孕|true\|false|true	
|<timeOfPreg>|孕期|整数|12（单位周）
|<breastFeeding>|是否哺乳	|true\|false
|<dialysis>|是否透析|true\|false
|<proxName>|代办人姓名|字符串
|<proxIDCard>|代办人身份证号|字符串
|<docID>	|医生工号|字符串
|<docName>|处方医生姓名|字符串
|<totalAmount>|处方金额|Float(门诊药品金额,住院部分,住院费用)
|<incisionType>|切口类型|字符串 ()
|<scr>|血肌酐浓度|数值
|<alt>|丙氨酸转氨酶|数值
|<ast>|天门冬氨酸转氨酶|数值
|<bsa>|肥胖指数|数值
|<drugSensivity>|菌检|true\|false
|<operation>|手术
|<operationCode>|手术代码	|字符串
|<operationName>|手术名称|字符串
|<operationStartTime>|手术开始时间Datetime YYYY-MM-DD HH:MM:SS格式，少于两位补0
|<operationEndTime>|手术结束时间Datetime YYYY-MM-DD HH:MM:SS格式，少于两位补0
|<incisionType>|切口类型|I(无菌)\|II(可能)\|III(已感染)
|<incisionStatus>|愈合类型|甲\|乙\|丙
|<inplant>|是否有植入物|true\|false
|<prescriptions>|药嘱列表
|<prescription>|药嘱
|<detailID>医嘱ID</detailID>
|<drug>|药品ID|字符串
|<drugName>|药品名称|字符串
|<regName>|商品名|字符串
|<specification>|含量规格|字符串
|<package>|包装规格|字符串
|<quantity>|数量|Float
|<packUnit>|包装单位|字符|eg.盒
|<unitPrice>|单价|Float
|<amount>|总价|Float
|<groupNo>|组号|字符串
|<firstUse>|首剂使用|true|false
|<prepForm>|剂型|字符串，参看剂型表
|<adminRoute>|给药途径|字符串，参看给药途径表
|<adminArea>|给药部位|字符串，参看给药部位表
|<adminFrequency>|给药频率|[0-9|\\.]+[次/小时\|次/半天\|次/天\|次/两天\|次/|三天\|次/周\|单次给药]
|<adminDose>|给药剂量|[0-9\|\\.]+[mg\|g\|kg]|30mg
|<adminMethod>|给药区域|字符串
|<continueDays>药品使用天数(门诊用)</continueDays> 
|<type>|类型|临时\|长期
|<adminGoal>|给药目的|预防\|治疗\|应急
|<docID>	|医生工号|字符串
|<docName>|医生姓名|字符串
|<docTitle>|医生职称|字符串
|<departID>|科室ID|字符串
|<department>|科室名称|字符串
|<nurseName>|护士名称|字符串
|<startTime>|开始时间|Datetime YYYY-MM-DD HH:MM:SS格式，少于两位补0
|<endTime>|结束时间|Datetime YYYY-MM-DD HH:MM:SS格式，少于两位补0
|<detailID>|医嘱ID|单次开药嘱的
|<hos_used_quaitity>|即时药品全院使用量(通用版不要求此字段)
| <depart_used_quantity>|即时药品科室使用量(通用版不要求此字段)
| <doc_used_quantity>|即时药品医生使用量(通用版不要求此字段)

> 合理引擎输出xml返回定义

```xml
<root>
	<message>
		<infos>
			<info>
				<drugName>相关联药品</drugName>
				<message>错误信息</message>													<source>来源</source>
				<severity>错误等级</severity>
				<advice>建议</advice>
				<detailID></detailID>
			</info>
			<info>
				<drugName>相关联药品</drugName>
				<message>错误信息</message>													<source>来源</source>
				<severity>错误等级</severity>
				<advice>建议</advice>
				<detailID></detailID>
			</info>
		</infos>
	</message>
	<isSuccess>
		成功标识（0不成功，1成功,用来判断服务器是否正常）
	</isSuccess>
	<saveOrEdit>0</saveOrEdit>   0代表:返回修改，1代表:继续保存和右上叉
</root>
```
> 引擎输出xml实例
```xml
<root>
	<message>
		<infos>
			<info>
				<drugName></drugName>
				<message>输入错误,男性不会怀孕.</message>									<source>参考来源(说明书)</source>
				<severity>5</severity>
				<advice></advice>
<detailID></detailID>
			</info>
			<info>
				<drugName>阿奇霉素</drugName>
				<message>严重肾功能不全者慎用。</message>
				<source>中国医师/药师临床用药指南</source>
				<severity>4</severity>
				<advice>权衡利弊使用。</advice>
				<detailID></detailID>
			</info>
		</infos>
	</message>
	<isSuccess>1</isSuccess>
<saveOrEdit>保存或修改标识（1保存,关闭，0返回修改）</saveOrEdit>
</root>
```
> <b>说明：
> 1. <severity>5</severity>表示的是警示等级，如果是8级，则对应的<saveOrEdit>0</saveOrEdit>只有0值，也就是只能修改不能继续保存。
> 2. 返回框中，点击右上角的关闭按钮，和界面的继续保存按钮，都是一样的效果，<saveOrEdit>1</saveOrEdit>返回值为1，继续保存。
> 3. 点击返回修改，<saveOrEdit>1</saveOrEdit>返回值为0.
