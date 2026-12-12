# mytv-sources

合并后的中文直播源播放列表，供电视端播放器（如柠檬TV）作为「自定义直播源」订阅。

- `mytv_sources.m3u`：449 个频道 / 767 条线路，分组为 央视 / 卫视 / 地方 / 影视 / 港澳台 / 其他
- 线路来自公开 IPTV 列表（Guovin/iptv-api、suxuang/myIPTV、YanG-1989/m3u、vbskycn/iptv、Kimentanm/aptv、iptv-org），按 myTV 的频道表过滤合并，每频道最多 5 条，生成时逐条测速、只保留能连通的地址
- 线路为第三方公开地址，可能随时失效，失效后重新生成即可

订阅地址（国内建议加 GitHub 加速前缀）：

```
https://ghproxy.net/https://raw.githubusercontent.com/123456816-spec/mytv-sources/main/mytv_sources.m3u
```

仅供个人学习使用，直播内容与商标权利归原权利人所有。

## 更换订阅地址

柠檬TV：设置 → 手机/电脑设置（或源加载失败页）会显示本机后台地址 `http://电视IP:10481`，在页面里改「自定义直播源」即可；改完在电视上清除缓存后重启应用。
