# 这个是做什么的

用来代替Kodi插件和TMM的刮削，获取电视剧和电影信息，并生成Kodi能识别的NFO文件。
> 需要保证 https://api.themoviedb.org 可以正常访问，或有可用的代理加速。

和Kodi插件相比，识别更准确，不会出现识别成20季等类似的低级错误，对于实在不能自动识别的文件和目录也可以人工介入更正，比用Kodi插件成本低。

和tinyMediaManager(TMM)相比更轻量，本项目可以实现全自动刮削，且可以使用inotify机制监听文件变动，实时刮削，下载任务创建完刮削就已经完成了，不需要人工干预，而且部分文件识别逻辑要优于TMM，本项目的部分算法也参考了TMM的方案，青出于蓝。

# 怎么使用

- 根据平台下载对应的二进制，配置config.json，参考：[配置文件](https://github.com/fengqi/kodi-metadata-tmdb-cli/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)
- 使用默认或者从tmdb申请一个token，链接：https://www.themoviedb.org/settings/api
- 放在后台运行，参考：[守护进程示例脚本](https://github.com/fengqi/kodi-metadata-tmdb-cli/wiki/%E5%AE%88%E6%8A%A4%E8%BF%9B%E7%A8%8B%E7%A4%BA%E4%BE%8B%E8%84%9A%E6%9C%AC)
- Kodi媒体库刮削更改为仅本地(Local Information Only)，根据需要启用 `启动时更新资料库` 或 `RPC通知`。

# 关于开源协议

我自己瞎写的，出发点是不管我这个项目能有多少人用，但是我不希望我或者别人免费开源的东西别人拿来盈利了，贡献者反而什么都没有。因为这几年经常有各种开源项目不乏各种出名的、应用非常广泛的，直到出现严重的漏洞才引起注意，这时候才有人注意到辛酸的维护者。