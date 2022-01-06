
### 全局方法：

```js
<NavBar fixed placeholder title="标题" left-arrow></NavBar>
```
### 局部方法：

```js
<NavBar fixed placeholder title="标题" left-arrow></NavBar>

import { NavBar } from 'lxnuoyan-ui';
export default {
  components: {NavBar},
};
```
#### NavBar props
| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| title  | String | 空 | 是 | 标题 |
| left-text | String | 空 | 否 | 左侧文案 |
| right-text  | String | 空 | 否 | 右侧文案 |
| left-color  | String | #1989fa | 否 | 左侧文案颜色 |
| color  | String | black | 否 | 标题颜色 |
| right-color | String | #1989fa | 否 | 右侧文案颜色 |
| left-arrow | Boolean | false | 否 | 是否显示左侧箭头 |
| fixed | Boolean  | false | 否 | 是否固定顶部 | 
| placeholder | Boolean  | false | 否 |  固定在顶部时，是否在标签位置生成一个等高的占位元素 |
| z-index | Number | 1 | 否 | 导航栏 z-index |
 
#### NavBar Events

| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| leftClick | function | 是 | 左侧点击触发回调事件 |
| rightClick| function | 是 | 右侧点击触发回调事件 |