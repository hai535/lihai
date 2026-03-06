# MD Viewer

一个轻量级的 Markdown 文件查看器，适用于 Windows 11。双击即可运行，无需安装任何依赖。

## 功能特性

- **即开即用** - 双击 `md-viewer.exe` 自动打开浏览器显示查看器
- **文件浏览器** - 左侧树形目录，点击 `.md` 文件即可预览
- **拖拽支持** - 直接把 `.md` 文件拖到浏览器窗口
- **Preview / Raw 切换** - 渲染视图和源码视图一键切换
- **代码语法高亮** - 支持多种编程语言的语法高亮
- **完美中文支持** - 中文 Markdown 内容正常显示
- **深色主题** - 舒适的深色界面

## 下载使用

1. 下载 `md-viewer.exe`（约 4.4MB）
2. 放到任意目录，双击运行
3. 浏览器自动打开，在左侧导航到你的 `.md` 文件

## 命令行用法

```bash
# 直接打开某个文件
md-viewer.exe path/to/your-file.md

# 不带参数则打开文件浏览器
md-viewer.exe
```

## 设为默认打开方式

1. 右键任意 `.md` 文件
2. 选择「打开方式」→「选择其他应用」
3. 找到 `md-viewer.exe`
4. 勾选「始终使用此应用打开 .md 文件」

## 技术栈

- **后端**: Go (net/http)
- **前端**: 原生 HTML/CSS/JS
- **Markdown 渲染**: [marked.js](https://github.com/markedjs/marked)
- **代码高亮**: [highlight.js](https://github.com/highlightjs/highlight.js)
- **编译**: 交叉编译为 Windows amd64 可执行文件

## 从源码构建

```bash
# 需要 Go 1.21+
cd md-viewer
GOOS=windows GOARCH=amd64 go build -ldflags="-s -w" -o md-viewer.exe .
```

## License

MIT
