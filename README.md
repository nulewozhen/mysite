# 失物招领处 · GitHub Pages 个人网站

这是一个纯 HTML/CSS/JavaScript 静态网站，无需构建工具。

## 文件结构

```text
mysite/
├── index.html
├── README.md
└── assets/
    └── music.mp3   # 可选：放入你有权使用的 MP3 音频
```

## 部署到现有 GitHub Pages 仓库

1. 下载并解压本项目。
2. 打开你的仓库：https://github.com/nulewozhen/mysite
3. 将 `index.html` 上传并覆盖仓库根目录中的旧 `index.html`。
4. 如需音乐，创建 `assets` 文件夹，把 MP3 命名为 `music.mp3` 后上传。
5. 提交（Commit）更改。等待 GitHub Pages 自动部署。
6. 访问 https://nulewozhen.github.io/mysite/

## 如何添加文章

在 `index.html` 的 JavaScript 中找到 `const articles = [`，复制已有文章对象并修改字段：

- `id`：文章编号
- `title`：标题
- `date`：日期
- `category`：分类
- `excerpt`：列表摘要
- `body`：正文，段落之间用空行分隔

注意：`body` 使用 JavaScript 模板字符串反引号包裹，正文中不要直接出现未转义的反引号。

## 音乐播放器

将 MP3 文件放到 `assets/music.mp3`。浏览器一般要求用户主动点击播放，网页不会自动播放音乐。请只使用你拥有版权或已获授权的音频。

## 访客计数

当前使用 CounterAPI.dev 的公开计数端点，命名空间为 `nullewozhen-mysite`。它依赖第三方服务，可能有访问限制或可用性变化；服务不可用时页面会显示提示，不会伪造数字。若要独立、长期可靠的统计，建议换成自己控制的统计服务。

## 功能说明

- 暗色/亮色主题：保存在当前浏览器的 localStorage。
- 实时钟表：使用访客设备的本地时间。
- 彩蛋：连续点击首页大标题 7 次，或键盘输入 `BURGER`。
- 文章档案馆：点击文章卡片阅读全文。
- 响应式布局：适配手机和桌面浏览器。
