# Uiineed Todo List

极简的网页版待办清单，无需登录，数据存在浏览器本地缓存。纯静态文件，双击 HTML 即可使用。

- `index.html` — 英文版
- `index-zh.html` — 中文版

本项目基于 [Ricocc/uiineed-todo-list](https://github.com/ricocc/uiineed-todo-list) 修改，遵循 MIT 许可。

## 本版本改动

- 顶部日期栏：切换前后一天，显示当天未完成数量，带「今天 / 明天」标记
- 可展开小月历：有未完成事项的日期带圆点，今天红框，选中的日期高亮
- 新增待办落到当前选中的日期；筛选、标记完成、清除已完成只作用于当天
- 右侧快捷操作按「查看 / 清理 / 数据」分组，清空类操作需二次确认
- 回收站条目显示原日期，支持还原和彻底删除
- 中英文两版功能一致，各自使用本地化文案

## 使用说明

Vue 通过 CDN 引入，不需要安装依赖，打开 HTML 文件即可使用。

原来「作者」弹窗里的个人信息，已精简为右上角一个「关于」入口，当前只显示来源说明和本仓库链接。想换成自己的信息，改这一段即可：

```html
<div class="nav" draggable="false">
    <div class="about">
        <div class="info">
            <div class="info-ico" @click="togglePop">关于</div>
            <div class="popup animated popIn" v-if="!popShow">
                <div class="author-info">
                    <div class="author-desc">这里写你自己的介绍。</div>
                </div>
                <a href="https://your-link" target="_blank" class="inspiration">⭐ 你的链接</a>
            </div>
        </div>
    </div>
    <div class="language switch-language">…</div>
</div>
```

#### 食用方法

- 所有提交操作支持回车键
- 拖拽待办上下移动可排序（仅 PC）
- 双击标语和待办可编辑
- 右侧是快捷操作
- 数据保存在浏览器本地
- 支持导出备份与导入，导入追加到现有列表

## 许可与致谢

原项目由 Ricocc 开发，MIT License，Copyright (c) 2025 Ricocc。

本仓库保留原始 [LICENSE](./LICENSE) 及版权声明；界面中不再包含原作者的打赏与个人宣传内容。

---

# English

A minimal web todo list. No login, data stored in your browser, static files only.

- `index.html` — English
- `index-zh.html` — Chinese

A customized fork of [Ricocc/uiineed-todo-list](https://github.com/ricocc/uiineed-todo-list), MIT licensed.

## Changes in this fork

- Date bar with previous / next day switching, unfinished count, and Today / Tomorrow labels
- Expandable mini calendar: dots on days with open tasks, today outlined, selected date highlighted
- New tasks are added to the selected date; filters and bulk actions apply to that day only
- Right sidebar grouped into View / Cleanup / Data, destructive actions require confirmation
- Trash entries keep their original date and support restore or permanent delete
- Chinese and English versions kept functionally in sync

## Usage

Vue is loaded from a CDN, no build step needed. Open the HTML file directly.

## License

MIT. See [LICENSE](./LICENSE). Original work by Ricocc, Copyright (c) 2025.