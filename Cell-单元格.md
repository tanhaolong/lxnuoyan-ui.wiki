### 介绍
单元格为列表中的单个展示项。

###  全局方法：
```js
 <Cell @CellClick="ConfirmClick" :isIcon="true" />
 ```
### 局部方法：
```js
<Cell @CellClick="ConfirmClick" :isIcon="true" />

import { Cell } from 'lxnuoyan-ui';
export default {
  components: {Cell},
};
```
#### Cell props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| title  | String | 标题 | 是 | 标题 |
| content | String | 显示内容 | 是 | 内容文本 |
| border  | String | true | 否 | 是否允许边框 |
| borderColor | String | #E4E5ED | 否 | 边框颜色 |
| titleWeight | String | normal | 否 | 标题粗细(normal、bold、bolder) | 
| titleColor | String | #1E223B | 否 | 标题颜色 |
| contentColor | String | #7B7F93 | 否 | 内容颜色 |
| isIcon | String | false | 否 | 是否显示跳转icon |
| fontsize | String | 16px | 否 | 字体大小 |

#### Cell Events

| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| CellClick | function | 是 | 点击触发回调事件 | 