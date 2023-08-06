在返回值的第一行加上这句

`Map<String, dynamic> responseData = jsonDecode(value.data);`

然后用`responseData`操作