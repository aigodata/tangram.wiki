占位符
# $n.column
批量操作中第n个操作结果的列值
### 示例
```
{
    "transaction":[
        {
            "insert":"table_a",
            "values":{
                ....
                "name":"t1",
                ...
            }
        },
        {
            "insert":"table_b",
            "values":{
                ...
                "name":"t2",
                "a_id":"$1.id",
                ...
            }
        }
    ]
}
```

