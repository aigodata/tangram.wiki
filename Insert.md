添加
# Attribute
## Type&Table
key为操作类型, value为数据表
insert：数据表
### 示例
```
{
    "insert":"user"
}
// 表别名
{
    "insert":"user as u" // 或者"user u"
}
```
## Values
添加的数据, key为数据表列, value为值. 错误的字段将被忽略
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
