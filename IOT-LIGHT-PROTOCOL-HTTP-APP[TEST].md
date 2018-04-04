本协议有既有的为亚马逊λ表达式上智能设备调用代码扩展而来。  

基础协议包括以下部分：    
* 设备管理    
* 设备控制  

# 设备管理  

## 获取设备列表  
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
   
  

## 获取设备和场景列表  
  
