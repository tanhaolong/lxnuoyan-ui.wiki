### 介绍
加载图标，用于表示加载中的过渡状态，在页面中间弹出黑色半透明提示。
### 全局方法：

```js
// vue3写法
import { getCurrentInstance,onMounted } from "vue";
const { ctx } = getCurrentInstance(); //获取上下文实例
export default {
setup(props,context) {
    onMounted(() => {
              ctx.$root.$Loading({title:'测试加载中',type:true}); // 开启等待提示框
              ctx.$root.$Loading({type:false}); // 关闭等待提示框
        });
    };
};

// vue2写法
export default {
 mounted() {
    this.$Loading({title:'测试加载中',type:true}); // 开启等待提示框
    this..$Loading({type:false}); // 关闭等待提示框
  },
};



```
### 局部方法：

```js
// vue2写法
import { Loading } from 'lxnuoyan-ui';
export default {
      mounted(){
        Loading({title:'测试加载中',type:true}); // 开启等待提示框
        Loading({type:false}); // 关闭等待提示框
    }
};

// vue3写法
import { Loading } from 'lxnuoyan-ui';
export default {
setup(props,context) {
    onMounted(() => {
        Loading({title:'测试加载中',type:true}); // 开启等待提示框
        Loading({type:false}); // 关闭等待提示框
        });
    };
};
```
#### Loading props
| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| type | Boolean | true | 是 | 显示状态 |
| loadingType | String | spinner | 否 | 图标类型 | normal、spinner |
| title | String | 加载中 | 否 | 显示文本 | 最多支持输入8个字符长度 |