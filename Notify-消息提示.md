### 介绍
在页面顶部展示消息提示，仅支持函数调用方式。

### 全局方法：

```js
// vue3写法
import { getCurrentInstance,onMounted } from "vue";
const { ctx } = getCurrentInstance(); //获取上下文实例
export default {
setup(props,context) {
    onMounted(() => {
              ctx.$root.$Notify({text:'测试',type:'success',duration:3000})
        });
    };
};

// vue2写法
export default {
 mounted() {
    this.$Notify({text:'测试',type:'success',duration:3000})
  },
};



```
### 局部方法：

```js
// vue2写法
import {Notify} from 'lxnuoyan-ui';
export default {
      mounted(){
        Notify({text:'测试',type:'success',duration:3000})
    }
};

// vue3写法
import {Notify} from 'lxnuoyan-ui';
export default {
setup(props,context) {
    onMounted(() => {
              Notify({text:'测试',type:'success',duration:3000})
        });
    };
};
```
### Notify props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| text  | String | 空 | 是 | 显示文本 |
| type  | String | primary | 否 | 弹窗类型 | primary：正常、warning：警告、error：错误、success：成功 |
| bgcolor | String | 空 | 否 | 背景颜色 | 属性不为空则覆盖弹窗类型颜色 |
| color | String | 空 | 否 | 文本颜色 | 属性不为空则覆盖弹窗类型颜色 |
| duration | Number | 3000 | 否 | 显示时长 |