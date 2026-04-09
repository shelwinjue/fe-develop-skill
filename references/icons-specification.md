# 图标类代码生成规范

如果在通过截图生成代码的过程中，遇到图标元素，需要生成图标相关的代码时，请优先使用`@ant-design/icons`中的图标

使用`@ant-design/icons`中图标的代码示例

```ts
// 图标的色值默认继承父元素
import { AntDesignOutlined } from '@ant-design/icons';
export function PageComponent() {
  return <AntDesignOutlined />
}
```

如果需要渲染禁止操作的图标，可以给图标添加className，在样式文件中设置为代表禁止操作的色值;如果需要渲染hover时高亮的图标，可以给图标添加className，在样式文件中设置为代表高亮的色值，高亮色值一般使用主题的主色调色值

## 如何确认使用哪个图标

1. 按顺序比对文件`assets/antd-icons-1.png`、`assets/antd-icons-2.png`、`assets/antd-icons-3.png`、`assets/antd-icons-4.png`、`assets/antd-icons-5.png`、`assets/antd-icons-6.png`、`assets/antd-icons-7.png`、`assets/antd-icons-8.png`，看看是否能找到UI匹配度高的图标，如果匹配度大于80%，则使用该图标，图标对应的图标组件名就是图标元素下方的文字部分
2. 如果找不到匹配度高的，则优先使用svg生成类似的图标