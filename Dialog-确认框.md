### 介绍

弹出模态框，常用于消息提示、消息确认，或在当前页面内完成特定的交互操作。

### 全局方法：

```js
<Dialog title="系统提示" content="这是测试内容" description="温馨提示：确认交易即授权手机号给平台。" DisalogType="confirm" @CancelClick="CancelClick" @ConfirmClick="ConfirmClick" />
```
### 局部方法：

```js
<Dialog title="系统提示" content="这是测试内容" description="温馨提示：确认交易即授权手机号给平台。" DisalogType="confirm" @CancelClick="CancelClick" @ConfirmClick="ConfirmClick" />

import { Dialog } from 'lxnuoyan-ui';
export default {
  components: {Dialog},
};
```

#### Dialog props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| content  | String | 空 | 是 | 弹窗内容 |
| title  | String | 温馨提示 | 否 | 弹窗标题 |
| align  | String | center | 否 | 对齐方式 |
| contentColor  | String | #1E223B | 否 | 弹窗内容颜色 |
| contentFontSize  | String | 32px | 否 | 弹窗内容字体大小 |
| description | String | 空 | 否 | 描述内容 |
| descriptionColor | String | #7B7F93 | 否 | 描述内容颜色 |
| descriptionFontSize | String | 22px | 否 | 描述内容字体大小 | 
| DisalogType | String | alert | 否 |  弹窗类型(alert、confirm) | alert为确认弹窗框，confirm为取消确认框 |
| cancelText | String | 取消 | 否 | 取消按钮文本 | 仅confirm取消确认框生效 |
| cancelColor | String | #727585 | 否 | 取消按钮颜色 |
| confirmText | String | 确认 | 否 | 确认按钮文本 |
| confirmColor | String | #29C594 | 否 | 确认按钮颜色 |

#### Dialog Events

| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| CancelClick | function | 是 | 取消按钮点击触发回调事件 | 仅confirm取消确认框生效 |
| ConfirmClick | function | 是 | 确认按钮点击触发回调事件 |