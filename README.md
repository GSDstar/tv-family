# tv-family

给亲戚家电视用的远程频道列表。

## 用途

电视端「电视直播」APK 启动时拉取本仓库的 `family.m3u` 作为频道列表。
拉不到就用本地缓存，再拉不到用 APK 内置兜底列表。

## 固定访问地址

```
https://gcore.jsdelivr.net/gh/GSDstar/tv-family@main/family.m3u
```

必须用 `gcore` 节点。`fastly` 和 `cdn` 节点在国内会 301 跳回 `raw.githubusercontent.com`，那个域名访问不通。

## 更新方法

1. 修改 `family.m3u`
2. 提交到 `main` 分支
3. 调一次 purge 让 CDN 立即刷新：

```
https://purge.jsdelivr.net/gh/GSDstar/tv-family@main/family.m3u
```

## 频道范围

CCTV-1 ~ CCTV-13。每个频道配置多条源，播放失败自动切换。

## 说明

本仓库只服务于自家、姨家、舅舅家三处。亲戚家不走 NAS 中转，直连上游源。