<h1 align="center">📝文本格式化</h1>

<p align="center">
  <a href="https://github.com/jyfqpky/TxtFormat" target="_blank">源码仓库</a>
  |
  <a href="/src/assets/UpdatedLogs.md" target="_blank">更新日志</a>
</p>

> 本项目基于 [laorange/paper-assistant](https://github.com/laorange/paper-assistant) 修改，遵循 AGPL-3.0 开源协议。mod by jyfqpky

## 功能

#### (1) 文本复制工具

😣在复制PDF中的文字时，有时会出现莫名其妙的空格、换行、全角字符或乱码。

😫如果手动删改，工作量巨大；如果直接全文替换，可能会误删英文单词间的空格。

💡开发这个项目正是为了解决这些问题。

🚩如何使用？可直接在页面上点击"使用说明"查看详细教程。

#### (2) 其他辅助功能

- 删除引用角标，如: [1], [2, 3], [4-7], (1), (2, 3), (4-7)...
- 全角字符转半角字符
- 批量替换字符
- 汉字繁简转换
- 中英文标点转换
- ······

## Q&A

#### 为什么不直接查找替换？

出现的若是空格的话，直接替换会误删英文单词中的空格；因此需要用到正则表达式来替换，有较高门槛。

#### 仅粘贴文本，复制到文本文档/记事本？

仅粘贴文本、复制到记事本是**去除格式**，但并不能去除空行空格乱码这样的干扰内容，因为这些是"内容"而不是"格式"。

#### 复制到浏览器地址栏？

浏览器地址栏本质上是一个**单行无格式输入框**，确实可以去除换行符，但并不能处理空格、乱码和全角字符。

#### 为什么不推荐使用OCR？

有条件复制粘贴的话还是不太建议用OCR，识别不准确的话会产生新的麻烦。

## 致开发者

😉为方便看代码的朋友，文本处理的方法都单独整理成了 [handlers.ts](https://github.com/jyfqpky/TxtFormat/blob/master/src/assets/ts/article-copy-tool/handlers.ts)，并写了注释、规范了接口：

```typescript
// handlers.ts
export interface TextHandler {
    activate: boolean,  // 默认是否启用
    description: string,  // 对该功能的描述
    executor: (text: string) => string  // 功能函数
}
```

😄若您有好的想法，欢迎在 GitHub 仓库上发起 [`pull request`](https://github.com/jyfqpky/TxtFormat/pulls) 😊

🥳若您觉得本项目还不错，可以在页面右上角为本项目点上一颗⭐~

## 开源协议

本项目基于 [laorange/paper-assistant](https://github.com/laorange/paper-assistant) 修改，遵循 [AGPL-3.0](./LICENSE) 开源协议。

- Copyright © laorange (原作者)
- mod by jyfqpky
