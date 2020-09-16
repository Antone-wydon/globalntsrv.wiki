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
    "result": "0",<br>
    "message": "success",<br>
    "data": {<br>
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
<br>