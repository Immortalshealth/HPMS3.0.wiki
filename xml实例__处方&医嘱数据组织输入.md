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