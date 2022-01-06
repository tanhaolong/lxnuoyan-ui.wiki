### 介绍
用于循环播放一组图片或内容。

### 全局方法：

```
<!-- 基本用法 -->
<Swipe class="swiper" style="height:300px;" @change="testClick1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
  </Swipe>

<!-- 竖屏用法 -->
<Swipe class="swiper" style="height:300px;" :vertical="true" @change="testClick1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
</Swipe>
<!-- 自定义滑块大小 -->
<!-- 目前不支持在循环滚动模式下自定义滑块大小，因此需要将 loop 设置为 false。 -->
<Swipe class="swiper" style="height:300px;" :height="250" :loop="false" :vertical="true" @change="testClick1" :initial-swipe="1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
  </Swipe>
<!-- 自定义指示器 -->
<Swipe class="swiper" style="height:300px;" @change="testClick1" :initial-swipe="1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
    <template #indicator>
       <div class="custom-indicator">{{swiperIndex + 1}}/3</div>
    </template>
  </Swipe>
```

### 局部方法：

```
<!-- 基本用法 -->
<Swipe class="swiper" style="height:300px;" @change="testClick1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
  </Swipe>

<!-- 竖屏用法 -->
<Swipe class="swiper" style="height:300px;" :vertical="true" @change="testClick1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
</Swipe>
<!-- 自定义滑块大小 -->
<!-- 目前不支持在循环滚动模式下自定义滑块大小，因此需要将 loop 设置为 false。 -->
<Swipe class="swiper" style="height:300px;" :height="250" :loop="false" :vertical="true" @change="testClick1" :initial-swipe="1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
  </Swipe>
<!-- 自定义指示器 -->
<Swipe class="swiper" style="height:300px;" @change="testClick1" :initial-swipe="1">
    <Swipe-item @click="testClick"><img src="https://img01.yzcdn.cn/vant/apple-1.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-3.jpg" alt=""></Swipe-item>
    <Swipe-item><img src="https://img01.yzcdn.cn/vant/apple-4.jpg" alt=""></Swipe-item>
    <template #indicator>
       <div class="custom-indicator">{{swiperIndex + 1}}/3</div>
    </template>
  </Swipe>

import { Swipe,SwipeItem } from 'lxnuoyan-ui';
export default {
  components: {Swipe,SwipeItem},
};
```
#### Swipe Props

| 参数 | 数据类型 | 默认值 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- | -- |
| vertical | Boolean | false | 否 | 是否为纵向滚动 |
| width | Number | 空 | 否 | 滑块宽度，单位为px |  |
| height | Number | 空 | 否 | 滑块高度，单位为px |  |
| initial-swipe | Number | 0 | 否 | 初始位置索引值 |  |
| autoplay | Number | 空 | 否 | 自动轮播间隔，单位为 ms |  |
| duration | Number | 500 | 否 | 动画时长，单位为 ms |  |
| show-indicators| Boolean | true | 否 | 是否显示指示器 |  |
| loop | Boolean | true | 否 | 是否开启循环播放 |  |
| indicator-color | String | #1989fa | 否 | 指示器颜色 |  |

#### Swipe Events


| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| change | function | 否 | 幻灯片改变触发回调事件 | 返回index下标 |

#### SwipeItem Events


| 事件名称 | 数据类型 | 必填 | 字段名称 | 备注 |
|  --  | -- | -- | -- | -- |
| click | function | 否 | 幻灯片点击触发回调事件 |

#### Swipe Slots

| 名称 | 说明 |
|  --  | -- |
| default | 轮播内容 |
| indicator | 指示器 |