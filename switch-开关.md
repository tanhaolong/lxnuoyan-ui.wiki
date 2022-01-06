### 介绍 

用于在打开和关闭状态之间进行切换。

### 全局方法：

```js
<Switch :value="true" @input="testClick2" />
<Switch @SwitchChange="testClick" />
```
### 局部方法：
```js
<Switch :value="true" @input="testClick2" />
<Switch @SwitchChange="testClick" />

import { Switch } from 'lxnuoyan-ui';
export default {
  components: {Switch},
};
```
#### Switch props
| 参数 | 数据类型 | 默认值 | 必填项 | 字段名称 | 备注 |
|---|---|---|---|---|---|
| color | String | #1989fa | 否 | 选中颜色 |
| size | String | 30px | 否 | 尺寸大小 |
| value | Boolean | null| 否 | 当前值 | 

#### Switch Events

| 参数 | 数据类型 | 必填项 | 字段名称 | 备注 |
|---|---|---|---|---|
| SwitchChange | function | 是 | 开关改变触发事件 | 若value值不填时将触发 |
| input| function | 否 | 开关改变触发事件 | 若value值自定义将触发 |
