关键字
# $now
当前时间, 数据源字段类型需要是时间类型(Date/Time/Timestamp/..)
### 示例
```
{
    "insert":"user",
    "values":{
        ...
        "create_time":"$now",
        ...
    }
}
```
# $uuid
Version 4 UUID
### 示例
```
{
    "insert":"user",
    "values":{
        ...
        "id":"$uuid",
        ...
    }
}
```
