# 本文背景
影视、音乐刮削的核心是文件名识别，其次是元数据，常见的数据源有：豆瓣、themoviedb、imdb、tmdb。

tinyMediaManager经常被大家简称TMM，是使用的比较广泛的手动刮削工具。我在实现本项目之前尝试过，受限于只能手动，所以还是自己实现了。

目前[这个项目](https://github.com/fengqi/kodi-metadata-tmdb-cli)已经接近全功能正常使用，但是在文件识别这块感觉还不是很满意，所以很好奇业界一般都是怎么识别的，最感兴趣的有：Kodi（我在索尼电视上使用）、infuse(iOS生态下的统治者)、Plex|Jellyfin|Emby（CS架构下最流行的3个服务器，其中Jellyfin免费）、tinyMediaManager。

个人简单估算了下，应该只有tinyMediaManager的代码量是最小的，其次是Java实现的，我也比较熟悉，所以先从tinyMediaManager入手。

tinyMediaManager 以下简称TMM，主要功能有：电影、电视剧刮削、字幕下载、Kodi远程控制，其中Kodi和字幕部分国内用户用的较少，后文直说电影、电视剧刮削功能。

# 文件扫描


# 文件识别


# 元数据获取