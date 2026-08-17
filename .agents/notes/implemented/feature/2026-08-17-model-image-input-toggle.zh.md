# Agent Note: Model image-input toggle in the Models settings page

Status: implemented

[English](2026-08-17-model-image-input-toggle.md) | 中文

## Problem

pi-ai 提供方下的多模态模型需要到 `$DSH_HOME/settings.yaml` 里写一行 `input: [text, image]`，因为 Models 页的模型目录只编辑 `id`、`name`、`contextWindow` 与 `maxTokens`。没有任何环节能去询问端点接受哪些模态，于是每个视觉模型都要离开产品去改文件。该字段的语义也要求一个刻意的控件，而不是自由表单：有用的写法只有纯文本（`[text]`）与文本加图片（`[text, image]`），而缺省 `input` 意为「继承目录」——那是朴素清空会意外造出的第三种状态。

## Decision

pi-ai 模型目录的每一行，在显示名称字段与展开操作之间都带一个无文字的图片输入开关。按下即显式写入该模型的 `input`：开启为 `[text, image]`，关闭为 `[text]`。按下状态由 `imageEnabled` 读取——`input` 是包含 `image` 的数组——按钮以 `aria-pressed` 暴露该状态，视觉上的按下态使用品牌色。两个方向都写入值而非取消字段，因为缺省 `input` 会保留已安装目录的记录，所以「关闭」必须把目录模型收窄为纯文本，而不是把目录记录的图片能力还给它。DeepSeek 目录编辑器不变：DeepSeek 官方 chat-completions 路由是纯文本的，且无法通过配置改变。

## Alternatives considered

**自由文本的模态字段。** 有用的写法只有两种，正是开关；键入还有输入 schema 会拒绝的未知模态的风险，裸数组编辑器则是为用户并不想表达的第三种状态增加表面积。

**以取消 `input` 来关闭图片。** 缺省字段会回退到目录，于是目录模型会继续提供用户刚关掉的图片能力——与手势恰好相反。

**第三种「继承」状态，让关闭移除字段。** 它会把隐藏的目录回退重新塞进行里，而开关的两种状态才是产品需要的；收窄目录模型已有显式的 `[text]` 写法。

## Consequences

手工声明与目录 pi-ai 模型的多模态配置都能在卡片上完成，不必再改 `settings.yaml`；两种显式写法让开关的效果与路由是否由目录背书无关。providers 指南中「表单没有对应字段」一句现在改为点名该按钮。模型行网格多出一列，已声明路由编辑器的浏览器无障碍 golden 记录了该开关。

## Testing

组件用例覆盖把未声明模型切到 `[text, image]`、把已声明图片的模型收窄到 `[text]`，各自断言写入的 `models` 数组与 `aria-pressed` 状态。已声明路由编辑器的无密钥浏览器 golden 记录了新按钮。
