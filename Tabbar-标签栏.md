### 全局方法：

```js
  <Tabbar v-model="active" selectColor="red" :border="true" @tabbarChange="testClick">
    <Tabbar-item name="测试1"  badge="2" icon="icon-user">测试1</Tabbar-item>
    <Tabbar-item name="测试2" dot icon="icon-location">测试2</Tabbar-item>
    <Tabbar-item name="测试3" icon="icon-location">测试3</Tabbar-item>
    <Tabbar-item name="测试4" icon="icon-location">测试4</Tabbar-item>
  </Tabbar>
```
### 局部方法：
```
<Tabbar v-model="active" selectColor="red" :border="true" @tabbarChange="testClick">
    <Tabbar-item name="测试1"  badge="2" icon="icon-user">测试1</Tabbar-item>
    <Tabbar-item name="测试2" dot icon="icon-location">测试2</Tabbar-item>
    <Tabbar-item name="测试3" icon="icon-location">测试3</Tabbar-item>
    <Tabbar-item name="测试4" icon="icon-location">测试4</Tabbar-item>
  </Tabbar>

import { Tabbar,TabbarItem } from 'lxnuoyan-ui';
export default {
  components: {Tabbar,TabbarItem},
};
```
#### Tabbar Props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| v-model  | String | 空 | 是 | 当前选中标签的名称 |
| border | Boolean | false | 否 | 是否显示外边框 |
| fixed  | Boolean | false | 否 | 是否固定在底部 |
| color | String | #646566 | 否 | 图标字体颜色 |
| select-color| String | #1989fa | 否 | 选中图表字体颜色 | 

#### TabbarItem Props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| icon | String | 空 | 是 | 图表class名称 |
| dot | Boolean | false | 否 | 是否显示图标右上角小红点 |
| badge  | String/Number | 空 | 否 | 图标右上角徽标的内容 |
#### 回调事件
| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| tabbarChange| function | 是 | 点击触发回调事件 | 返回选中项name值 |

