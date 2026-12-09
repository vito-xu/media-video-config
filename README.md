# media-video-config

TVBox / FongMi 配置发布仓库。只存放运行期需要的文件，供 jsDelivr 国内加速。

## 目录

- `config.json` — 站点与直播入口配置
- `js/` — type:3 QuickJS 爬虫
- `live/` — 内置直播源

## 设备配置地址

```
https://cdn.jsdelivr.net/gh/vito-xu/media-video-config@main/config.json
```

备用（实时、不受 CDN 缓存影响）：

```
https://raw.githubusercontent.com/vito-xu/media-video-config/main/config.json
```

## 更新

本仓库由主仓库 `vito-xu/media-video` 的 `tools/publish-config.sh` 同步生成，请勿直接手改。

## 说明

主仓库包含 Android 工程和大体积构建产物（>90MB），超过 jsDelivr 50MB 限制，
因此拆出本轻量仓库专门做配置托管。
