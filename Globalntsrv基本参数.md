# 读取报警基本参数
### GET方法<br>
<table width=100%>
<tr><td>URL</td><td>	http://ip:port/sdkapi/params.cgi?cmd=getalarmparams</td></tr>
<tr><td>路径</td><td>	sdkapi/params.cgi</td></tr>
<tr><td>参数</td><td>	cmd为命令字，所有操作均通过cmd指定，为必填字段，当cmd=getalarmparams时为读取报警基本运行参数</td></tr>
<tr><td>返回</td><td>	HTTP/1.1 200 OK<br>
Content-Type: Application/JSON<br>
Content详见【返回结果】</td></tr>
</table>

### POST方法<br>
<table width=100%>
<tr><td>URL</td><td>	http://ip:port/sdkapi/params.cgi</td></tr>
<tr><td>路径</td><td>	sdkapi/params.cgi</td></tr>
<tr><td>数据</td><td>	
在Head中指定Content-Type:text/plain<br>
Content数据一定要采用JSON格式，如下：<br>
{"cmd":"getalarmparams"}<br>
cmd为命令字，所有操作均通过cmd指定，为必填字段，当cmd=getparams时为读取基本运行参数
</td></tr>
<tr><td>返回</td><td>	HTTP/1.1 200 OK<br>
Content-Type: Application/JSON<br>
Content详见【返回结果】</td></tr>
</table>

### 返回结果
200OK返回的数据为JSON，原始数据如下：<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"result": "0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"message": "success",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"data": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"ver": "1.0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"used367": "0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"returnalarmrestore": "0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"startrunupload3ff": "0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"upload3ff": "0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"timminghost": "0",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"extracode": "",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"secretkey": "",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"timeout": [<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"index": "1",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "10"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"index": "2",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "10"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"index": "3",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "10"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"index": "4",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "10"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"index": "5",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "10"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"index": "6",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "10"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>

字段说明如下表<br>
<table>
<tr><td>字段</td><td>类型</td><td>描述</td></tr>
<tr><td>result</td><td>string</td><td>操作结果，0-表示成功，其他为错误代码</td></tr>
<tr><td>message</td><td>string</td><td>操作结果描述，可能为空</td></tr>
<tr><td>data</td><td>object</td><td>操作结果对象，也可能是数组对象</td></tr>
<tr><td>ver</td><td>string</td><td>协议版本</td></tr>
<tr><td>used367</td><td>string</td><td>0-不上报367事件报告，1-上报367事件报告</td></tr>
<tr><td>returnalarmrestore</td><td>string</td><td>0-不上报报警恢复事件报告，1-上报报警恢复事件报告</td></tr>
<tr><td>startrunupload3ff</td><td>string</td><td>保留，已不使用</td></tr>
<tr><td>upload3ff</td><td>string</td><td>保留，已不使用</td></tr>
<tr><td>timminghost</td><td>string</td><td>主机校时</td></tr>
<tr><td>extracode</td><td>string</td><td>扩展码，主要用于用户中心帐号前缀</td></tr>
<tr><td>secretkey</td><td>string</td><td>通讯密钥</td></tr>
<tr><td>timeout</td><td>Object</td><td>数据对象，数据如下：<br>
[{"index":"1","value":"10"},//网络1通讯超时，index为网络号，value为超时时间，单位为秒<br>
{"index":"2","value":"10"},//网络2通讯超时，index为网络号，value为超时时间，单位为秒<br>
{"index":"3","value":"10"},//网络3通讯超时，index为网络号，value为超时时间，单位为秒<br>
{"index":"4","value":"10"},//网络4通讯超时，index为网络号，value为超时时间，单位为秒<br>
{"index":"5","value":"30"},//网络5通讯超时，index为网络号，value为超时时间，单位为秒<br>
{"index":"6","value":"30"}]//网络6通讯超时，index为网络号，value为超时时间，单位为秒<br>
</td></tr>
</table>

# 设置报警基本参数
### GET方法
不支持<br>
### POST方法
<table>
<tr><td>URL</td><td>http://ip:port/sdkapi/params.cgi</td></tr>
<tr><td>路径</td><td>/sdkapi/params.cgi</td></tr>
<tr><td>数据</td><td>在Head中指定Content-Type:text/plain<br>
Content数据一定要采用JSON格式，如下：<br>
{<br>
    "cmd": "setalarmparams",<br>
    "params": {<br>
        "ver": "1.0",<br>
        "used367": "0",<br>
        "returnalarmrestore": "0",<br>
        "startrunupload3ff": "0",<br>
        "upload3ff": "0",<br>
        "timminghost": "0",<br>
        "extracode": "",<br>
        "secretkey": "",<br>
        "timeout": [<br>
            {<br>
                "index": "1",<br>
                "value": "10"<br>
            },<br>
            {<br>
                "index": "2",<br>
                "value": "10"<br>
            },<br>
            {<br>
                "index": "3",<br>
                "value": "10"<br>
            },<br>
            {<br>
                "index": "4",<br>
                "value": "10"<br>
            },<br>
            {<br>
                "index": "5",<br>
                "value": "30"<br>
            },<br>
            {<br>
                "index": "6",<br>
                "value": "30"<br>
            }<br>
        ]<br>
    }<br>
}<br>
详细字段说明参见表4.1.1-2<br>
</td><tr>
<tr><td>返回</td><td>HTTP/1.1 200 OK
Content-Type: Application/JSON
Content为返回修改后的参数，参见[获取报警基本参数]
</td></tr>
</table>