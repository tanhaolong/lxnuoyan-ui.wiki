### 介绍
用于对事物进行评级操作。

###  全局方法：
```js
  <Rate @RateChange="testClick" />
  <Rate half @RateChange="testClick" />
  <Rate :value="3.2" mode="fill" readonly half @RateChange="testClick" />
 ```
### 局部方法：
```js
  <Rate @RateChange="testClick" />
  <Rate half @RateChange="testClick" />
  <Rate :value="3.2" mode="fill" readonly half @RateChange="testClick" />

import { Rate } from 'lxnuoyan-ui';
export default {
  components: {Rate},
};
```
#### Rate props
| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| size  | String | 30px | 否 | 图标大小 |
| mode | String | line | 否 | 填充模式 | line（线性）、fill（填充性）|
| margin | String | 2px | 否 | 元素距离 |
| border-color | String | #c8c9cc | 否 | 未选中边框颜色 | mode为line生效 |
| half | Boolean | false | 否 | 是否半星 | 
| readonly | Boolean | false  | 否 | 是否只读 |
| fill-color | String | #eeeeee | 否 | 填充颜色 | mode为fill生效 |
| color | String | #FFD31F | 否 | 选中颜色 |
| count | Number | 5 | 否 | 图标总数 |
| value | Number | 空| 否 | 当前值 |

#### Rate Events 

| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| RateChange | function | 是 | 点击触发回调事件 | 