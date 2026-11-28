# NeuraLab 部署包

每个 HTML 已内联全部本地 CSS/JS，**互相独立、可直接部署**。仅依赖三个 CDN（Tailwind / ECharts / TensorFlow.js），需在线访问。

## 部署方式（任选）

**GitHub Pages**
1. 新建仓库，把本目录全部文件上传到根目录
2. Settings → Pages → Branch 选 main / root → 保存
3. 访问 `https://<用户名>.github.io/<仓库名>/`

**腾讯云 / 其他静态托管**：把本目录全部文件上传到静态网站根目录即可。

**本地预览**
```bash
python -m http.server 8899
# 浏览器打开 http://localhost:8899/index.html
```

## 页面

| 文件 | 页面 |
|---|---|
| index.html | 训练面板（真实 TensorFlow.js 训练） |
| cluster.html | 超算中心（每台打开页面的设备=一台服务器节点） |
| tasks.html | 训练任务历史 |
| datasets.html | 数据集目录 |
| terminal.html | 全屏终端（汇聚所有页面日志） |

入口：`index.html`。多开几个窗口即可在超算中心看到多节点上线。
