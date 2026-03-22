# ChatGPT 对话归档增强版

一个基于 Tampermonkey 的 ChatGPT 对话导出脚本，支持个人空间、团队空间、项目空间的对话导出，并在原版基础上增强了附件导出、思考链可选导出、导出格式可选等能力。

本项目基于 [huhusmang/ChatGPT-Exporter](https://github.com/huhusmang/ChatGPT-Exporter) 二次开发而成。  
原项目提供了 ChatGPT 对话导出的核心能力；当前版本主要补充了更灵活的导出控制选项，方便做长期归档、资料备份和对话整理。

## 项目说明

原始项目：

- 项目地址：[https://github.com/huhusmang/ChatGPT-Exporter](https://github.com/huhusmang/ChatGPT-Exporter)

本项目保留并继承了原项目的核心能力，包括：

- 从 ChatGPT 网页端导出对话
- 支持 ZIP 打包导出
- 支持 Markdown 和 JSON 两种导出内容形式
- 支持个人空间、团队空间、项目空间等导出场景

在此基础上，本项目新增和增强了以下功能：

- 导出时可选择仅导出 `Markdown`
- 导出时可选择仅导出 `JSON`
- 导出时可选择同时导出 `Markdown + JSON (ZIP)`
- 可选择是否保留 AI 思考链内容
- 可选择是否导出聊天中上传的附件
- 导出 Markdown 时自动附带附件索引列表
- 对选择会话导出的界面做了布局优化，避免底部操作按钮被遮挡

## 主要功能

### 1. 多空间导出

脚本支持以下导出空间：

- 个人空间
- 团队空间
- 项目空间

其中：

- 项目空间导出时会按项目自动分组
- 团队空间支持自动检测 Workspace ID
- 也支持进入“选择对话导出”模式进行精细化导出

### 2. 导出格式可选

当前支持三种导出格式：

- `仅 Markdown`
- `仅 JSON`
- `Markdown + JSON (ZIP)`

行为说明：

- 单个对话、且不导出附件时，如果选择 `仅 Markdown` 或 `仅 JSON`，会直接下载对应单文件
- 批量导出或全量导出时，会生成 ZIP文件
- 如果开启了附件导出，即使只导出单个对话，也会使用 ZIP 打包，方便同时包含聊天文件和附件文件

### 3. AI 思考链内容可选导出

脚本支持控制是否保留 AI 思考链内容。

默认行为：

- 默认 **不保留** 思考链内容

判断逻辑主要参考对话节点中的这些信息：

- `metadata.reasoning_status = "is_reasoning"`
- `metadata.reasoning_status = "reasoning_ended"`

同时还兼容过滤以下内容：

- `content_type = "thoughts"` 的思考节点
- `content_type = "reasoning_recap"` 的思考结束提示
- 某些由 `tool` 角色产生的思考汇总文本节点

也就是说，在关闭思考链导出时，脚本会尽量避免把这类思考内容导出到 Markdown 或 JSON 中。

### 4. 导出上传附件

如果用户在对话中上传了文件，脚本可以在导出聊天内容时一并导出附件。

当前实现方式：

- 从对话 JSON 中的 `message.metadata.attachments` 收集附件信息
- 根据附件的 `file_id` 和对话 `conversation_id` 请求实际下载地址
- 下载后写入 ZIP 中对应的附件目录

导出结构示例：

```text
某个对话_xxxxxxxx.md
某个对话_xxxxxxxx.json
某个对话_xxxxxxxx_attachments/
  file1.pdf
  file2.png
```

同时，Markdown 文件末尾会自动增加附件列表，便于定位附件文件。

### 5. 选择对话导出

脚本支持在导出前先筛选和勾选对话。

支持的筛选条件包括：

- 标题/项目名/ID 搜索
- 范围筛选：全部、仅项目、仅项目外
- 状态筛选：全部、未归档、已归档
- 时间筛选：按创建时间或更新时间
- 日期范围筛选

## 使用方式

### 安装方式

1. 先在浏览器中安装 Tampermonkey 扩展
2. 新建一个用户脚本
3. 将当前项目中的 [Tampermonkey.js](/Users/shenlinjie/Code/tmp/Tampermonkey.js) 内容完整复制进去
4. 保存脚本
5. 打开 [https://chatgpt.com](https://chatgpt.com/) 或 [https://chat.openai.com](https://chat.openai.com/)

脚本加载成功后，页面右下角会出现导出按钮：

- `Export Conversations`

### 基本导出流程

1. 点击页面右下角的 `Export Conversations`
2. 选择导出空间：
   - 个人空间
   - 项目空间
   - 团队空间
3. 选择导出方式：
   - 导出全部
   - 选择对话导出
4. 根据需要设置导出选项：
   - 导出格式
   - 是否保留 AI 思考链
   - 是否导出上传附件
5. 开始导出

### 导出选项说明

#### 导出格式

- `仅 Markdown`
- `仅 JSON`
- `Markdown + JSON (ZIP)`

#### 保留 AI 思考链内容

- 开启：会保留 reasoning/thoughts 相关内容
- 关闭：会尽量过滤思考链和思考结束提示

#### 导出上传附件

- 开启：附件会被下载并打包进 ZIP
- 关闭：只导出聊天文本内容

## 导出结果说明

### JSON 文件

JSON 文件保留对话原始结构，适合：

- 数据归档
- 脚本分析
- 二次开发
- 调试导出逻辑

### Markdown 文件

Markdown 文件适合：

- 直接阅读
- 知识库整理
- 导入 Obsidian、Typora、Markdown 编辑器
- 做手工归档

如果附件导出开启，Markdown 文末还会包含附件列表。

### ZIP 文件

ZIP 用于打包以下内容：

- Markdown 文件
- JSON 文件
- 附件目录
- 失败附件的错误说明文件（如果某个附件请求失败）

## 适用场景

本项目适合以下场景：

- 备份个人 ChatGPT 历史对话
- 归档项目空间中的技术讨论
- 导出团队空间中的知识沉淀
- 保存上传到对话中的论文、截图、资料文件
- 构建本地知识库
- 对对话数据进行进一步分析或再处理

## 兼容性说明

该脚本依赖 ChatGPT 网页端当前的前端接口结构。

需要注意：

- ChatGPT 的前端接口可能随时间调整
- 附件下载接口尤其依赖当前网页端的真实请求格式
- 若后续 OpenAI 修改了文件下载相关接口，附件导出功能可能需要重新适配

如果出现附件下载失败，ZIP 中通常会生成一个 `.download-error.txt` 文件，可用于排查接口变化。

## 注意事项

- 首次使用前，建议先打开任意一个对话，确保页面能获取 Access Token
- 团队空间导出时，如果未自动识别 Workspace ID，可手动输入
- 如果此前已保存过旧版设置，`localStorage` 中的设置值会覆盖默认值
- 关闭思考链导出时，脚本会尽量过滤思考内容，但仍依赖当前对话数据结构；若 OpenAI 修改消息结构，过滤规则也可能需要同步更新

## 文件说明

当前项目核心文件：

- [Tampermonkey.js](/Users/shenlinjie/Code/tmp/Tampermonkey.js)：主脚本
- [README.md](/Users/shenlinjie/Code/tmp/README.md)：项目说明文档

## 致谢

感谢原项目作者：

- [huhusmang/ChatGPT-Exporter](https://github.com/huhusmang/ChatGPT-Exporter)

本项目是在原项目基础上的实用增强版，重点面向“更可控的导出”和“更完整的归档”。
