# 这个是做什么的

用来代替Kodi的刮削插件，获取电视剧和电影信息，并生成Kodi能识别的NFO文件。

和Kodi插件相比，这个更灵活且更快速，对于不能识别的文件和目录可以灵活调整规则等，且可以使用inotify机制监听文件变动，实时刮削，下载任务创建完刮削就已经完成了。

> 需要保证 https://api.themoviedb.org 可以正常访问。

# 怎么使用

- 根据平台下载对应的二进制，配置config.json，填入电影和电视剧的目录，支持多个，并从tmdb申请一个token，链接：https://www.themoviedb.org/settings/api。
- 以守护进程方式运行程序，Windows下推荐使用WinSW，Linux下推荐使用systemd，Mac下使用launchctl，群晖可使用 Upstart Script。详情参考：[守护进程示例脚本](https://github.com/fengqi/kodi-metadata-tmdb-cli/wiki/%E5%AE%88%E6%8A%A4%E8%BF%9B%E7%A8%8B%E7%A4%BA%E4%BE%8B%E8%84%9A%E6%9C%AC)
- Kodi媒体库刮削更改为仅本地，建议启用 `启动时更新资料库`。

# 关于开源协议

我自己瞎写的，出发点是不管我这个项目能有多少人用，但是我不希望我或者别人免费开源的东西别人拿来盈利了，贡献者反而什么都没有。因为这几年经常有各种开源项目不乏各种出名的、应用非常广泛的，直到出现严重的漏洞才引起注意，这时候才有人注意到辛酸的维护者。