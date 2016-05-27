
### URL
* /api/  
_METHOD: POST/GET_                              
API接口
* /  
_METHOD: POST_  
上传文件至默认位置
* /{module}  
_METHOD:POST_    
上传文件至{module}下
* /{module}/{yyyymmdd}/{md5}.{type}  
_METHOD: GET_  
获取文件，与实际存放路径对应，如果存在，就省了php的处理过程

### 目录
/index.php 入口  
/{module}/ 各个模块文件夹  
/{module}/{yyyymmdd}/ 按日期存放  
/d/ 默认模块文件所在文件夹  
/d/{yyyymmdd}/ 默认模块文件也按日期存放
/_app/ 应用程序文件夹  
/_app/config/ 配置  
/_app/logs/ 日志  
/_app/scripts/ 脚本  
/_app/libs/ 库文件  
/_app/libs/Upload.class.php 上传  
/_app/libs/File.class.php 文件操作  
/_app/libs/Image/ 图片处理  
/_app/libs/Image/Abstract.class.php 图片处理虚类  
/_app/libs/plugins/ 插件目录  