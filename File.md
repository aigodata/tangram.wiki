导出文件
### 类型
文件名字符串
### 支持的文件类型
Excel(xls/xlsx), 其他文件类型待添加
### 示例
```
{
  "select":"user",
  "fields":["id", "name as username", "role.name as rolename", "detail.*"],
  "join":["role", "detail"],
  "where":"phone!=null",
  "file":"xlsx" // File type suffix, or "user.xlsx", specify the file name
}
```