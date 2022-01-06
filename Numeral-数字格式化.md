 **介绍** 
用于格式化金额，转换为符合使用场景的显示方式。

 **使用方法：** 
```bash
this.$Numeral({num:11110000.12,type:'CHINESENUMERAL'}) // 转换为中文大写 返回：壹千壹百拾壹万元壹角贰分
this.$Numeral({num:11110000.12,type:'COMMASEPARATED'}) // 转换为逗号间隔格式 返回：11,110,000.12
this.$Numeral({num:'111,100,00.124',type:'UNCOMMASEPARATED'})// 反逗号格式化， 返回：11110000.124
 ```
| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| num | Number | null | 是 | 显示数字滚动文本 | 当type为UNCOMMASEPARATED时数据类型为String |
| type | String | null | 是 | 转换类型（CHINESENUMERAL：转换为中文大小写 、COMMASEPARATED：转换为逗号分割数字、UNCOMMASEPARATED：逗号分割数字转换为普通数字类型） |