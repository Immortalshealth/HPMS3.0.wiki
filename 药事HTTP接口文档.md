### 1. 全局变量

### 2. 环境变量
> http://ip:端口/hpms

### 3. 默认文档

> 药事管理软件Dll调用的两个接口:
> ###### 1. 调取说明书
> ###### 2. 调取警示信息

### 4. HTTP接口
#### 4.1 调取说明书

> 基本信息

| 接口名称 | 调取说明书 |
| - | - |
| 接口地址 | $path$/api/getHisSms |
| 请求方法 | GET |
| 请求数据类型 | X-WWW-FORM-URLENCODED |
| 响应类型 | JSON |
| 状态 | 有效 |
| 接口描述 | 根据药品ID调用说明书

> 请求参数

| 参数名称 | 是否必须 | 数据类型 | 默认值 | 描述
| - | - | - | - | - |
| ypmcid | true | string | 0600320 | 药品ID

> 响应参数

| 参数名称 | 是否必须 | 数据类型 | 描述 |
| - | - | - | - |
| fileNames | true | string | 说明书库中该药品全部厂家名称(通过^·^拼 接) |
| ypmc | true | string | 药品名称 | 
| flag | true | number | 1. 正常显示说明书 !(不显示); 2. 系统 无对应厂家的说明书 ,以下为其它厂家说明 书!(标红显示); 3. 系统 无对应厂家规格的说明 书,以下为其它厂家其 它规格的说明书!(标红 显示) |
| hisFileName | true | string | 药品厂家名称(下拉框选中的) |
| sms | true | object | 说明书内容(拼接好的 html标签)
| hisSpec | true | string | 规格(下拉框选中的)
| specs | true | array | 说明书库中该药品全部规格

> 示例数据
```javascript
{
    fileNames: "^.^浙江海正药业股份有限公司^.^浙江巨泰药业有限公司·····",
    "ypmc": "阿莫西林胶囊",
    "flag": 1,
    "hisFileName": "山东鲁抗医药股份有限公司",
    "sms": {
        "content": "<p class=\"MsoNormal\"> <span style = \"line-height:115%;font-family:宋体;\">核准日期:<span>2007</span>年<span>01</span>月 <span>10</span>日<span></span></span> </p>",
        "isContentHtml": "1",
        "titleHtml": "<dd><a href=\"#content_item_1\" title=\"【药品名称】\">"
    },
    "hisSpec": "0.25G",
    "specs": [
        "0.125G", "0.25G"
    ]
}
```

#### 4.2 调取警示信息

> 基本信息

| 接口名称 | 调取警示信息 |
| - | - |
| 接口地址 | $path$/api/engineServle |
| 请求方法 | GET |
| 请求数据类型 | X-WWW-FORM-URLENCODED |
| 响应类型 | JSON |
| 状态 |  |
| 接口描述 | 跑引擎调取警示信息

> 请求参数

| 参数名称 | 是否必须 | 数据类型 | 默认值 | 描述
| - | - | - | - | - |
| xml | true | string |  | 跑引擎的信息

> 响应参数

| 参数名称 | 是否必须 | 数据类型 | 描述 |
| - | - | - | - |
| message | true | string | 警示消息内容,如:每天给药剂量不合适 |
| type | true | string | 警示消息类型,如:用法用量、不规范、给药途径 | 
| source | true | string | 警示消息来源依据,如:说明书
| severity | true | number | 严重级别,如:3、4、 5、8
| messageId | true | string | 警示消息ID
| drugName | true | string | 药品名称
| advice | true | string | 建议,如:本药一日剂 量不应超过4g。
| detailId | true | string | (无)
| coDetailId | true | string | (无)
| drugId | true | string | (无)

> 示例数据
```javascript
[{
    "message": "本品一般情况下应避免与非诺贝特胶囊0.16g同时应用。",
    "type": "相互作用",
    "source": "说明书",
    "severity": 5,
    "messageId": "1456196610265",
    "drugName": "辛伐他汀滴丸10mg",
    "detailId": "",
    "advice": "避免同时使用。",
    "coDetailId": "",
    "drugId": ""
}, {
    "message": "本药与辛伐他汀滴丸10mg合用,可增加严重肌肉毒性发生的危险。",
    "type": "相互作用",
    "source": "说明书",
    "severity": 4,
    "messageId": "1415948994502",
    "drugName": "非诺贝特胶囊0.16g",
    "detailId": "",
    "advice": "避免与辛伐他汀滴丸10mg合用。如若合用,应严密观察肌肉毒性迹象,严重时停药。",
    "coDetailId": "",
    "drugId": ""
}, ······]
```

