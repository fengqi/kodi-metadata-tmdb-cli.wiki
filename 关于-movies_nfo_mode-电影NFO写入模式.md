不同于剧集类只有一种格式，电影支持两种：`movie.nfo` 和 `<VideoFileName>.nfo`，其实Kodi官方更推荐使用后一种，但是这里我更推荐使用前一种，为什么呢？

因为根据经验，TTG、馒头、朋友(FRDS)、彩虹岛等部分资源会附带一个NFO文件，这个文件除了炫酷其实用处不大，但是恰巧名字就是`<VideoFileName>.nfo`，正好与Kodi推荐的格式冲突，如果使用这种会导致NFO文件被覆盖，PT软件就会提示需要重新检验。

说明白了我为什么推荐前一种，再来说说为啥官方推荐后一种，大意就是就算使用了`movie.nfo`，如果你导出媒体库，导出的文件还是会创建 `<VideoFileName>.nfo` 文件，再导入的时候就会有两个文件，后续就会有一些问题，我不知道有多少人会导出媒体库，但是我个人是没有这个需求的。

> If you use movie.nfo and later Export your library to Separate Files, Kodi will still create the nfo file in the <VideoFileName>.nfo format and two nfo files will exist. If a Refresh or rescan is run in future, and the above setting is still enabled, the <VideoFileName>.nfo file will be ignored in favour of movie.nfo, which means any changes you may have made to the library entry (play counts, watched status etc) will not be re-scanned back into the library.

但是这里有一个特例，就是如果电影文件不在一个单独的目录，而是单文件，那么创建的 NFO 文件还是会使用 `<VideoFileName>.nfo` 格式

参考：
[NFO files/Movies](https://kodi.wiki/view/NFO_files/Movies)