事务, 由transaction节点包裹多个Json操作
### 类型
数组类型, 每个数组元素是一个常规的Json操作
### 示例
```
{
  "transaction":[
    {
      "insert":"table_a",
      "values":{
        "column_a":"v",
        "column_b":1
      }
    },
    {
      "update":"table_b",
      "values":{
        "column_a":"v",
        "column_b":2
      }
      "where":["column_c=1"]
    }
  ]
}
```