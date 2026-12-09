# TokenHOI

**TokenHOI: Leveraging a Codebook Prior for Monocular Human-Object Interaction Reconstruction**

AAAI 2027

Zhipeng Yu, Yuzhou Zheng, Yangang Wang

School of Automation, Southeast University

TokenHOI combines a learned interaction codebook with visual evidence to reconstruct 3D humans and objects from monocular videos.

**Code coming soon.** Code and usage instructions will be added in a future update.

![TokenHOI reconstruction overview](assets/images/fig01_teaser.jpg)

## 页面维护

这是一个无需构建的静态项目页面，仅包含论文简介和图示，便于后续更新。

- `index.html`：标题、作者、简介和项目链接。
- `styles.css`：页面样式与移动端布局。
- `assets/images/fig01_teaser.jpg`：论文原始图示。

可以直接打开 `index.html` 预览，或在仓库目录运行：

```bash
python -m http.server 8000 --bind 127.0.0.1
```

随后访问 [本地预览](http://127.0.0.1:8000)。

## 发布到 GitHub Pages

将文件推送到 GitHub 后，在仓库 **Settings → Pages → Build and deployment** 中选择 **Deploy from a branch**，分支选择 `main`，目录选择 `/ (root)`，然后保存。

发布成功后的预计网址为 [TokenHOI 项目页面](https://zhipengyu28.github.io/TokenHOI/)。当前本地初始化不代表页面已经上线。

配置说明见 [GitHub Pages 官方文档](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。
