## time模块
import time  
time.time()的值为1577328638.2247293，单位s，type为float
## 使用js
pip install pyExecJS  
import execjs  
js = execjs.compile(""" """)  
返回值=js.call("函数名"，函数参数)  
## md5和sha1
内置hashlib
```  
import hashlib
md5=hashlib.md5()
md5.update("...") #传入byte数组
md5.hexdigest() ##返回str
sha1=hashlib.sha1()
sha1.update("...") #传入byte数组
sha1.hexdigest() ##返回str
```
