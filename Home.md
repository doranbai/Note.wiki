## app_process运行java程序
新建一个AS空工程，在build.gradle中修改
apply plugin: 'com.android.library'
注释掉//applicationId

新建一些java文件，需要实现main函数

然后编译，会生成 app\build\intermediates\packaged-classes\debug\classes.jar
用dx工具将classes.jar转换为dex包

```
app\build\intermediates\packaged-classes\debug>D:AndroidSdk\Sdk\build-tools\29.0.2\dx.bat --dex --output=./class-dex.jar classes.jar
```
将转换完的dex包push到//data/local/tmp目录下

```
# CLASSPATH=/data/local/tmp/jar文件或者dex文件名字 app_process ./ 包名.主类名
```
