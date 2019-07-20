更新
# Attribute
## Type&Table
key为操作类型, value为数据表
update：数据表
### 示例
```
{
    "update":"user"
}
// 表别名
{
    "insert":"user as u" // 或者"user u"
}
```
## Values
操作的数据, key为数据表列, value为值. 错误的字段将被忽略
### 示例
```
{
  "values":{
    "column_a:1,
    "column_b":"v",
    ...
  }
}
```
## Where
查看[查询Where](https://github.com/aigodata/tangram/wiki/Query)