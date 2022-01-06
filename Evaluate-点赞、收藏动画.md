### 介绍

喜欢、点赞、收藏触发交互动画效果，支持自定义颜色、模式的评价交互组件。
 
### 全局方法：

```js
<Evaluate icon="like"></Evaluate>
<Evaluate icon="praise" mode="fill" @evaluateChange="testClick2" :value="switchvalue" selectedcolor="green" size="50px"></Evaluate>
<Evaluate icon="collection" size="50px"></Evaluate>
```

### 局部方法：
```js
<Evaluate icon="like"></Evaluate>
<Evaluate icon="praise" mode="fill" @evaluateChange="testClick2" :value="switchvalue" selectedcolor="green" size="50px"></Evaluate>
<Evaluate icon="collection" size="50px"></Evaluate>

import { Evaluate } from 'lxnuoyan-ui';
export default {
  components: {Evaluate},
};
```

#### Evaluate props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| icon | String | like | 否 | 图标类型 | like：喜欢【心形】、collection:收藏【五角星】、praise: 点赞【大拇指】 |
| mode | String | line | 否 | 显示模式 | line：线条模式、fill：填充模式 |
| selectedcolor | String | null | 否 | 选中状态填充颜色 | 点赞默认颜色：#F36F6F、收藏默认颜色：#FFD31F |
| size | String | 30px | 否 | 图标大小 |
| value | Boolean | null | 否 | 当前值 |

 #### Evaluate Events

| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| evaluateChange| function | 是 | 点击触发回调事件 |

