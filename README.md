# 中国电视直播源（稳定版 m3u）

56 个频道：央视 18 套 + CGTN + 37 个省级卫视。每一路都经过真实 TS 分片测速（4 轮）和 ffmpeg 抽帧台标核对，不是直接抄来的列表。

## 订阅地址（任选一条，四通道均实测 HTTP 200 且内容一致）

1. jsDelivr（推荐，国内直连较快）

```
https://cdn.jsdelivr.net/gh/zmh1888/tv-live-m3u@main/tv.m3u
```

2. ghfast.top 加速

```
https://ghfast.top/https://raw.githubusercontent.com/zmh1888/tv-live-m3u/main/tv.m3u
```

3. gh-proxy.com 加速

```
https://gh-proxy.com/https://raw.githubusercontent.com/zmh1888/tv-live-m3u/main/tv.m3u
```

4. GitHub 原始地址（部分网络环境无法直连）

```
https://raw.githubusercontent.com/zmh1888/tv-live-m3u/main/tv.m3u
```

## 节目单 EPG

```
http://epg.51zmt.top:8000/e.xml
```

## 怎么用

- 安卓电视 / 盒子：影视仓、TVBox、DIYP、TiviMate，把上面任一地址填成订阅源
- iPhone / iPad：iPlayTV、GSE Smart IPTV
- Windows：PotPlayer 按 Ctrl+U 粘贴地址

## 维护说明

- 播放列表文件：`tv.m3u`（UTF-8，113 行，10288 字节）
- jsDelivr 有缓存，更新后需强制刷新：地址后加 `?v=20261216`，或访问
  `https://purge.jsdelivr.net/gh/zmh1888/tv-live-m3u@main/tv.m3u` 清缓存
