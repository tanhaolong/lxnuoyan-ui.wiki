### 介绍
在页面中间弹出黑色半透明提示，用于消息通知、加载提示、操作结果提示等场景。

### 全局方法：

```js
// vue3写法
import { getCurrentInstance,onMounted } from "vue";
const { ctx } = getCurrentInstance(); //获取上下文实例
export default {
setup(props,context) {
    onMounted(() => {
              ctx.$root.$Toast({message:'提示文本内容',duration:3000});
        });
    };
};

// vue2写法
export default {
 mounted() {
    this.$Toast({message:'提示文本内容',duration:3000});
  },
};



```
### 局部方法：

```js
// vue2写法
import {Toast} from 'lxnuoyan-ui';
export default {
      mounted(){
        Toast({message:'提示文本内容',duration:3000});
    }
};

// vue3写法
import {Toast} from 'lxnuoyan-ui';
export default {
setup(props,context) {
    onMounted(() => {
              Toast({message:'提示文本内容',duration:3000});
        });
    };
};
```
#### Toast props
| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| message  | String | 空 | 是 | 弹窗内容 |
| position | String | center | 否 | 显示位置（top、center、bottom） |
| type | String | none | 否 | 提示类型：success：成功、error：错误、warning：警告、none：不显示图标
| duration | Number | 3000 | 否 | 提示的延迟时间 |