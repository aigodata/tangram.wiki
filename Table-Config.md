数据表配置, 默认路径为classpath下的**tables**文件夹, 可通过框架配置的**table_config_path**属性更改.
在数据表配置路径下面创建每个数据源的表配置文件夹, 每个文件夹的名称为框架配置的数据源名称, 每个文件夹下面是数据表的配置文件.
## 例
### 数据源配置
```
{
    "datasources": {
        "myds": {
            "url": "jdbc:mysql://localhost:3306/tangram",
            "username": "tangram",
            "password": "123456",
            ...
        }
    }
}
``` 
### 数据表配置目录结构(classpath下)
```
* tables
  * myds
    * table1.json
    * table2.json
    ...
```
## Attribute
### table (未实现)
### columns
数据库表的列，Json对象，key为列名, value为列配置
### json_key
返回Json格式数据的时候, 表节点的名称
