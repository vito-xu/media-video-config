# media-video-config

TVBox / FongMi 配置发布仓库。只存放运行期需要的文件。

## 目录

- `config.json` — 站点与直播入口配置
- `js/` — type:3 QuickJS 爬虫
- `py/` — type:3 Python 爬虫（账号中心）
- `live/` — 内置直播源

## 设备配置地址（统一使用这个）

```
https://vito-xu.github.io/media-video-config/config.json
```

GitHub Pages 托管：固定 URL、缓存 10 分钟、push 后自动构建（1-2 分钟生效）。
设备端**不需要**加 `?v=` 之类的参数。

备用（仅当 Pages 访问异常时）：

```
https://cdn.jsdelivr.net/gh/vito-xu/media-video-config@main/config.json
```

> jsDelivr 的 `@main` 是分支缓存，长达 12 小时且全球节点不一致，
> 曾出现同一地址不同设备拿到不同版本的问题，因此不再作为主地址。

## 账号中心（B 站扫码登录）

`account` 是 `type: 3` 的 py 源，依赖 APK 内置 Python 运行时：
python flavor 或官方 2.7.2 可用；自编译的 java flavor 没有 `libpython3.8.so`，
进入该站点会是空白页。

凭证只写设备本地 `Path.py()/account/bili.json`，不写配置、不进备份。

## 更新

本仓库由主仓库 `vito-xu/media-video` 的 `tools/publish-config.sh` 同步生成，请勿直接手改。

## 说明

主仓库包含 Android 工程和大体积构建产物（>90MB），超过 jsDelivr 50MB 限制，
因此拆出本轻量仓库专门做配置托管。GitHub Pages 从本仓库 `main` 分支根目录直接发布。
