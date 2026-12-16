# KMusic

KMusic 是一款用 Flutter 开发的 **Android 和 Windows 音乐播放器**。把本地专辑、在线歌单和电台放在一起听，也可以点开封面，看逐字歌词随歌声亮起，或让粒子和频谱跟着鼓点跳动。

**[下载安装包与查看更新记录](https://github.com/yeyuchen198/KMusic/releases)** · [Android 截图](#android-界面预览) · [Windows 截图](#windows-界面预览)

<p align="center">
  <img src="screenshots/20261215/home.jpg" width="31%" alt="现在就听与最近播放" />
  <img src="screenshots/20261215/player.jpg" width="31%" alt="播放页与封面倒影" />
  <img src="screenshots/20261215/lyrics.jpg" width="31%" alt="逐字歌词与逐行翻译" />
</p>

## 下载安装

在 [GitHub Releases](https://github.com/yeyuchen198/KMusic/releases) 中打开最新版本，展开 **Assets**，选择对应平台的安装包。

| 平台 | 安装方法 | 蓝奏云备用下载 |
| --- | --- | --- |
| Android 7.0 及以上 · ARM64 | 下载并安装 `.apk` 文件 | [Android 版](https://wwr.lanzoui.com/b01bjdh1xc) · 提取码 `aafb` |
| Windows x64 | 完整解压 `KMusic-Windows-x64-*.zip`，运行 `KMusic.exe` | [Windows 版](https://wwr.lanzoui.com/b01bjdh1yd) · 提取码 `5pzb` |

Windows 版请解压到有写入权限、不含中文的路径，例如 `D:\KMusic`。更新前请先从系统托盘退出播放器，并保留原有用户数据。

## 从哪里开始

- **找音乐**　从酷我、网易云、酷狗和哔哩哔哩搜索音乐，也可以在云听、蜻蜓 FM 和喜马拉雅收听电台。想按年代或曲风找歌，试试「酷狗音乐 → 专区」。
- **整理音乐库**　按艺术家、专辑或文件夹浏览本地歌曲，匹配封面和歌词，编辑音乐标签。歌曲、歌单、歌手和专辑都能收藏，支持备份和恢复数据。
- **看歌词**　在 Apple Music 风格播放页点击封面，切换到歌词。长按歌词可以调节动效、字重、行距、对齐和时间偏移，翻译可嵌在原文下方。也支持桌面歌词。
- **看节奏**　滑到播放页的可视化界面，试试封面粒子、低音炮振膜、封面律动环或粒子海。可视化配色可以跟随封面，也能同时显示歌词。
- **批量下载**　在歌单里多选歌曲，按音质加入下载队列。在下载管理中可以暂停、继续和重试，支持分别保留同一首歌的不同音质。

### Android

在「设置 → 外观 → 界面风格」切换「流畅视界」或「经典」。使用流畅视界时，上滑底部播放栏即可展开播放页，下拉收起。可以调整主题色、深色背景和玻璃效果，也可以让首页、搜索和音乐库随封面换色。

音效包括系统均衡器、低音增强、混响和 DynamicsProcessing。使用 ExoPlayer 时，还可以在「均衡器 → ExoPlayer 专属音效」中调节低音、立体声宽度和双耳空间渲染。部分音效取决于设备支持。

### Windows

Windows 版使用 MPV 播放，保留桌面侧栏和多种播放页布局。下载、试听缓存和封面缩略图默认跟随程序所在盘符保存，可在「设置 → 数据」中查看路径。

## Android 界面预览

### 首页、探索与搜索

<p align="center">
  <img src="screenshots/20261215/home-black.jpg" width="31%" alt="纯黑背景的首页" />
  <img src="screenshots/20261215/explore.jpg" width="31%" alt="探索插画入口" />
  <img src="screenshots/20261215/search.jpg" width="31%" alt="多音源搜索" />
</p>

### 音乐库与本地歌曲

<p align="center">
  <img src="screenshots/20261215/library.jpg" width="31%" alt="音乐库与最近收藏" />
  <img src="screenshots/20261215/songs.jpg" width="31%" alt="本地单曲列表" />
  <img src="screenshots/20261215/artists.jpg" width="31%" alt="艺术家网格" />
</p>

### 酷狗推荐与歌单

<p align="center">
  <img src="screenshots/20261215/kugou.jpg" width="31%" alt="酷狗音乐推荐" />
  <img src="screenshots/20261215/online-playlist.jpg" width="31%" alt="用封面生成背景的在线歌单" />
  <img src="screenshots/20261215/recent-playlists.jpg" width="31%" alt="最近歌单" />
</p>

### 歌单、可视化与关于

<p align="center">
  <img src="screenshots/20261215/playlist.jpg" width="31%" alt="本地歌单详情" />
  <img src="screenshots/20261215/visualizer.jpg" width="31%" alt="音乐可视化与单行歌词" />
  <img src="screenshots/20261215/about.jpg" width="31%" alt="关于 KMusic 与更新入口" />
</p>

### 均衡器与音效

<p align="center">
  <img src="screenshots/20261215/equalizer.jpg" width="31%" alt="系统均衡器与 ExoPlayer 专属音效入口" />
  <img src="screenshots/20261215/dynamics.jpg" width="31%" alt="DynamicsProcessing 音调与均衡器" />
  <img src="screenshots/20261215/reverb.jpg" width="31%" alt="环境混响设置" />
</p>

<details>
<summary>查看早期版本截图</summary>

<p align="center">
<img src="screenshots/Screenshot_20260418_095436_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095532_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095554_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095625_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095702_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095713_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095758_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095811_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095859_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095905_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095910_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_095929_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_100207_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_100219_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_100233_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_100248_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_101119_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_101141_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_101211_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_101242_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_101421_com.example.mediaplayer_test.jpg" width="30%" />
<img src="screenshots/Screenshot_20260418_101459_com.example.mediaplayer_test.jpg" width="30%" />
</p>

</details>

## Windows 界面预览

### 播放页与双语歌词

封面和歌词并排显示，背景随专辑封面换色。点击截图可查看原图。

<p align="center">
  <a href="screenshots/20261216/player.png"><img src="screenshots/20261216/player.png" width="98%" alt="Windows 播放页，绿色流光背景、封面倒影与双语歌词" /></a>
</p>

播放控件展开时可以切歌或拖动进度条，收起后只保留封面、歌词和播放进度。

<p align="center">
  <a href="screenshots/20261216/player-controls.png"><img src="screenshots/20261216/player-controls.png" width="48%" alt="播放控件展开，显示进度条和播放按钮" /></a>
  <a href="screenshots/20261216/player-lyrics.png"><img src="screenshots/20261216/player-lyrics.png" width="48%" alt="播放控件收起，显示英文歌词和中文翻译" /></a>
</p>

### 本地音乐、收藏与下载

<p align="center">
  <a href="screenshots/20261216/artists.png"><img src="screenshots/20261216/artists.png" width="48%" alt="浅色主题下的本地艺术家网格" /></a>
  <a href="screenshots/20261216/songs-dark.png"><img src="screenshots/20261216/songs-dark.png" width="48%" alt="深色主题下的本地单曲列表" /></a>
</p>

<p align="center">
  <a href="screenshots/20261216/favorites.png"><img src="screenshots/20261216/favorites.png" width="48%" alt="我的收藏，按歌曲、歌单、歌手和专辑分类" /></a>
  <a href="screenshots/20261216/downloads.png"><img src="screenshots/20261216/downloads.png" width="48%" alt="下载管理，查看下载任务和已完成的歌曲" /></a>
</p>

### 在线音乐与电台

<p align="center">
  <a href="screenshots/20261216/kugou.png"><img src="screenshots/20261216/kugou.png" width="48%" alt="酷狗音乐推荐歌单" /></a>
  <a href="screenshots/20261216/kugou-zones.png"><img src="screenshots/20261216/kugou-zones.png" width="48%" alt="酷狗音乐专区，按曲风、地区和年代浏览" /></a>
</p>

<p align="center">
  <a href="screenshots/20261216/kugou-search.png"><img src="screenshots/20261216/kugou-search.png" width="48%" alt="酷狗音乐搜索结果" /></a>
  <a href="screenshots/20261216/netease-charts.png"><img src="screenshots/20261216/netease-charts.png" width="48%" alt="网易云音乐榜单" /></a>
</p>

<p align="center">
  <a href="screenshots/20261216/bilibili.png"><img src="screenshots/20261216/bilibili.png" width="48%" alt="哔哩哔哩视频搜索结果" /></a>
  <a href="screenshots/20261216/radio.png"><img src="screenshots/20261216/radio.png" width="48%" alt="电台搜索与 AsiaFM 频道列表" /></a>
</p>

### 音效设置

可以选用内置预设，也可以调节 10 段均衡器并保存自己的配置。

<p align="center">
  <a href="screenshots/20261216/equalizer.png"><img src="screenshots/20261216/equalizer.png" width="98%" alt="Windows 音效设置，包含均衡器、音量、速度和音调调节" /></a>
</p>

## 致谢

- 音乐标签与桌面播放　[metatagger](https://pub.dev/packages/metatagger)、[mpv_audio_kit](https://pub.dev/packages/mpv_audio_kit)
- 在线音乐与视频　[bilibili-api](https://github.com/Nemo2011/bilibili-api)、[APlayer](https://github.com/rRemix/APlayer)、[Meting](https://api.qijieya.cn/meting/)、[KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)
- 流光背景与歌词动效　[Shadertoy](https://www.shadertoy.com/view/wdyczG)、[Pear Wall](https://github.com/Nevodev/Pear-Wall)、[Sonify](https://github.com/XiaoZhi0729/Sonify)、[Apple Music-like Lyrics](https://github.com/amll-dev/applemusic-like-lyrics)
- 空间音效与可视化　[RawS-Music](https://github.com/QFDY-GZC/RawS-Music)、[Mineradio](https://github.com/XxHuberrr/Mineradio-paused)

本项目仅用于学习与交流。在线内容和可用音质以各平台的服务及账号权益为准，请遵守相关平台的使用规范与版权政策。
