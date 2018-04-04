本协议有既有的为亚马逊λ表达式上智能设备调用代码扩展而来。  

基础协议包括以下部分：    
* 设备管理    
* 设备控制  

# 1 设备管理  

## 1.1 获取设备列表  
访问地址：/user/device/list  
返回数据格式：  
> {
>  "errorCode":0,  
>  "data":  
>  {  
>    "deviceList": [  
>      {
>        "deviceId":"101",  
>        "deviceTypeId":1,  
>        "deviceTypeName":"LIGHT_IO",  
>        "customerName":"light",  
>        "state":true  
>      }  
>    ]    
>  }   
>}  
   
curl命令：  
curl -X GET \  
    -H "x-ms-sh-appkey:您app的appkey" \  
    -H  "x-ms-sh-amazontoken:获取到的amazon token" \  
    "https://header/user/device/list"  

## 1.2 获取设备和场景列表  
  
## 1.3 获取单个设备的当前状态信息  
访问地址：/user/device/someone/:deviceid  
其中deviceId可以在获取设备列表的时候获取。  
  
