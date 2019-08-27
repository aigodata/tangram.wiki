导出文件
### 类型
文件名字符串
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
