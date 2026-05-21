# 专利交底书生成工具

一个纯前端的小工具，帮助研发人员填写表单后一键生成标准格式的专利交底书（.docx）。

## 使用方式

### 方式1：直接打开（最简单）
用浏览器打开 `index.html` 即可使用，无需服务器。

### 方式2：部署到 GitHub Pages

1. 新建 GitHub 仓库（例如 `patent-tool`）
2. 上传 `index.html` 到仓库根目录
3. 进入 Settings → Pages → Source 选择 main branch
4. 访问 `https://你的用户名.github.io/patent-tool/`

### 方式3：公司内部服务器
将 `index.html` 放到任意静态文件服务器目录下即可。

## 功能

- 11 个输入区域，覆盖专利交底书全部章节
- 一键填入示例数据（点击"填入示例数据"按钮）
- 客户端生成 .docx，无需后端服务器
- 自动按「案件名_时间戳」命名文件

## 文件结构

```
patent-tool/
└── index.html          # 单文件完整工具（含CSS/JS）
```

## 依赖

- [docx.js](https://github.com/dolanmiu/docx)（CDN加载，无需安装）

## 技术说明

- 纯 HTML + CSS + JavaScript，无框架依赖
- 使用 docx.js 在浏览器端直接生成 Word 文档
- 兼容 Chrome/Firefox/Safari/Edge
