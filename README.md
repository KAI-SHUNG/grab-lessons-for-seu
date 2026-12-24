# 东南大学选课助手（个人增强版）

> **免责声明**：本项目仅用于前端技术与用户脚本的学习、研究与开发交流，请勿用于任何违反学校选课管理规定或影响选课秩序的用途，使用本项目产生的一切后果由使用者自行承担。

本项目 Fork 自 [julymiaw/grab-lessons-for-seu](https://github.com/julymiaw/grab-lessons-for-seu)（基于上游 `v3.5.1`），保留原版选课核心、请求节奏与队列结果核验机制，并针对实际选课痛点做了若干功能增强与修复。

> 本仓库未发布到 Greasy Fork，直接通过本页提供的 GitHub 链接或脚本文件安装即可。

[一键安装 v3.5.4](https://raw.githubusercontent.com/KAI-SHUNG/grab-lessons-for-seu/main/%E4%B8%9C%E5%8D%97%E5%A4%A7%E5%AD%A6%E6%8A%A2%E8%AF%BE%E5%8A%A9%E6%89%8B%E4%BF%AE%E6%94%B9%E7%89%88-3.5.4.user.js) · [本仓库源码](https://github.com/KAI-SHUNG/grab-lessons-for-seu) · [上游原仓库](https://github.com/julymiaw/grab-lessons-for-seu)

## 相比上游新增的功能与改进

1. **修复体育课等页面「添加」按钮不显示**：兼容教学班方括号内带有项目说明的序号格式（如 `[01-篮球]`、`[01－太极拳]`），同时避免误匹配前缀相同的序号。
2. **待选课程拖动排序**：列表新增「排序」列与拖动把手（`↕`），可直接拖拽调整提交优先级，并在本地持久化顺序；抢课运行或搜索期间自动锁定排序。
3. **下次登录后自动开始抢课**：面板底部新增一次性预约按钮，点击预约后，下次重新进入选课页并在自动恢复当前会话课程凭证（`secretVal`）后自动开始抢课；恢复期间可随时点击取消，触发一次后自动复位。（**说明**：该功能按“下一次加载选课页”判定，因此预约后**直接刷新当前页面（如按 F5）也会触发**。）
4. **优化默认搜索恢复速度**：将默认搜索「每页数量」调整为 `60`、「翻页延迟」调整为 `100 ms`（原为 `20` / `500 ms`），显著减少重新登录后跨类别找课的等待时间；已保存的自定义配置不会被覆盖。

## 安装教程

### 准备工作

在浏览器（Chrome / Edge / Firefox）中安装用户脚本管理器 **[Tampermonkey（篡改猴）](https://www.tampermonkey.net/)**。

> Chrome / Edge（Manifest V3）用户安装完 Tampermonkey 后，需在浏览器「扩展管理」页面开启 **允许运行用户脚本**（或开启「开发者模式」），否则脚本不会生效。

### 方式一：通过链接直接安装（推荐）

1. 直接点击：[安装 东南大学抢课助手修改版 v3.5.4](https://raw.githubusercontent.com/KAI-SHUNG/grab-lessons-for-seu/main/%E4%B8%9C%E5%8D%97%E5%A4%A7%E5%AD%A6%E6%8A%A2%E8%AF%BE%E5%8A%A9%E6%89%8B%E4%BF%AE%E6%94%B9%E7%89%88-3.5.4.user.js)。
2. 浏览器会自动跳转到 Tampermonkey 安装确认页，点击 **安装** 即可。

### 方式二：手动复制代码安装（无法直连 Raw 时使用）

1. 在仓库中打开 [`东南大学抢课助手修改版-3.5.4.user.js`](https://github.com/KAI-SHUNG/grab-lessons-for-seu/blob/main/%E4%B8%9C%E5%8D%97%E5%A4%A7%E5%AD%A6%E6%8A%A2%E8%AF%BE%E5%8A%A9%E6%89%8B%E4%BF%AE%E6%94%B9%E7%89%88-3.5.4.user.js)，点击右上角复制全部源码（或下载该文件）。
2. 点击浏览器右上角 Tampermonkey 图标 → **添加新脚本** → 清空编辑器默认内容并粘贴源码 → 按 `Ctrl + S` 保存。

> **注意**：如果之前安装过上游原版或其他版本，请在 Tampermonkey 面板中**只启用一份**选课助手，避免同一页面重复挂载。

## 发送方式与默认参数

- **同步**：当前一门／组的 HTTP 请求返回后，等待设置的间隔，再发送下一门／组。
- **异步**：发送当前一门／组后，按设置的间隔继续发送下一门／组。
- **分组**：每次同时发送设定数量的课程，默认 3 门。
- **循环**：继续尝试尚未选上、且没有未决提交的课程，可设置循环次数。

队列结果单独跟踪，A 课程排队不会挡住 B 课程发送。同一教学班正在提交、排队或结果待核实时不重复发送。收到最终推送后更新状态；未收到推送时查询官网已选课程。“待核实”的课程可在官网已选列表中确认。

### 默认参数

| 设置 | 默认值 |
| --- | --- |
| 同步单个间隔 | 300 ms |
| 异步单个间隔 | 350 ms |
| 分组发送间隔 | 1000 ms |
| 搜索每页数量 | 60 |
| 搜索翻页延迟 | 100 ms |

已有的自定义设置会保留。需要二次确认的课程会弹出官网确认框，确认后继续提交。

## 保存与隐私

设置和待选课程保存在当前站点的本地存储中。token、`secretVal` 从当前会话读取，不持久化，不上传到第三方。

## 开发

源码分为界面、选课核心和官网适配三个模块，构建后生成一个可直接安装的用户脚本。

使用 Node.js 22 或以上：

```sh
pnpm install --frozen-lockfile
pnpm run build
pnpm test
```

安装文件：`东南大学抢课助手修改版-3.5.4.user.js`。

- `src/seu-core.js`：课程解析、队列状态、提交与调度。
- `src/compat-runtime.js`：官网请求与页面集成。
- `src/legacy-ui.js`：操作面板。
- `tools/build.cjs`：生成安装文件。

上游参考：[原仓库更新日志](https://github.com/julymiaw/grab-lessons-for-seu/blob/main/CHANGELOG.md) · [上游 Greasy Fork 原发布页](https://greasyfork.org/zh-CN/scripts/482811) · [上游测试发布页](https://greasyfork.org/zh-CN/scripts/594721)。
