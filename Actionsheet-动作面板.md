### 介绍
底部弹起的模态面板，包含与当前情境相关的多个选项。

### 全局方法：

```js
<Actionsheet :Action="list" :modelType="false" @ActionChange="testClick" @CancelClick="testClick"  />
```

### 局部方法：

```
<Actionsheet :Action="list" :modelType="false" @ActionChange="testClick" @CancelClick="testClick"  />

import { Actionsheet } from 'lxnuoyan-ui';
export default {
  components: {Actionsheet},
};
```
#### Actionsheet Props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| modelType  | Boolean | false | 是 | 是否显示 |
| Action | Array | [] | 是 | 面板选项列表 | 例：[{id:1,value:'测试内容1'},{id:2,value:'测试内容2'},{id:3,value:'测试内容3'}] |

#### Actionsheet Events


| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| ActionChange| function | 是 | 按钮点击触发回调事件 | 回调例子：{id:1,value:'测试内容1'} |
| CancelClick| function | 是 | 取消按钮点击触发回调事件 |