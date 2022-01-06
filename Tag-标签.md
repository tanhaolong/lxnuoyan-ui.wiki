### 介绍
对不同维度进行简单的标记和分类。

###  全局方法：
```js
  <Tag type="primary">标签</Tag>
  <Tag type="success">标签</Tag>
  <Tag type="danger">标签</Tag>
  <Tag type="warning">标签</Tag>
 ```
### 局部方法：
```js
  <Tag type="primary">标签</Tag>
  <Tag type="success">标签</Tag>
  <Tag type="danger">标签</Tag>
  <Tag type="warning">标签</Tag>

import { Tag } from 'lxnuoyan-ui';
export default {
  components: {Tag},
};
```
#### Tag props
| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| plain | Boolean | false | 否 | 是否空心 |
| round | Boolean | false | 否 | 是否圆角 |
| mark | Boolean | false | 否 | 是否标记 |
| closeable | Boolean | false | 否 | 是否为可关闭标签 |
| type| String | primary | 否 | 标签类型 | 可选值：primary、success、danger、warning |
| size | String | 14px | 否 | 标签大小 |
| color | String | #7B7F93 | 否 | 文本颜色 |
| bgcolor | String | 空 | 否 | 背景颜色 |

#### Tag Events

| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| CloseClick | function | 否 | 点击关闭触发回调事件 | 仅在closeable为true时生效 |