# 碎记 · PWA

语音 / 文字 / 图片随手记录，自动归类，日 / 周 / 月小结。纯静态网页应用，数据保存在本机浏览器。

## 本地运行

任意静态服务器即可，例如：

```bash
python3 -m http.server 8080
```

然后浏览器打开 `http://localhost:8080`。直接双击 `index.html` 也能使用，但 Service Worker 离线缓存需要 HTTP 环境。

## 部署

GitHub Pages：Settings → Pages → Source 选择 **Deploy from a branch**，分支 `main` / 根目录 `/`。

## 功能（M0）

- 文字记录、关键词自动分类、待办与金额识别、勾选完成
- 分类筛选与搜索
- 日 / 周 / 月统计图表与自动小结
- 提醒时间设置（仅 PWA 运行时生效；iOS 关闭后无后台推送）
- JSON 导出 / 导入备份、离线缓存

## 待办（M1+）

- 语音识别（Web Speech / 端侧模型）
- 拍照 OCR
- Web Push 服务端定时推送
- 图片与音频附件
