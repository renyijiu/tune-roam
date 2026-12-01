# 随声 / Tune Roam

Android 上的全球网络电台。共享的 Kotlin 核心不依赖 Android，以后可以加一个 SwiftUI 的 iOS 壳。安装包在 [Releases](https://github.com/renyijiu/tune-roam/releases) 页面下载。

数据来自 [Radio Browser](https://api.radio-browser.info/) 的公开 API。灵感来自网页电台 [RoamDial](https://www.v2ex.com/t/1249321)：按世界各地浏览电台。随声不是 RoamDial，名字、包名和代码都与它无关。

> **English.** Tune Roam is an Android internet radio app built on the public [Radio Browser](https://www.radio-browser.info/) directory. Spin a dotted globe to roam between countries, search by name, tag or country, and skip to the next station with streams probed in advance. It plays in the background through Media3 (notification, lock screen, headset, Bluetooth and car controls), runs on Android TVs and projectors with a remote, levels loudness across stations, and keeps an offline station list for when the directory is unreachable. The core is Kotlin Multiplatform with no Android dependency, so an iOS shell can be added later. Build with JDK 21 and the Android SDK: `./gradlew :app:androidApp:assembleDebug`. The rest of this README is in Chinese. Licensed under [MIT](LICENSE).

<p>
  <img src="docs/screenshots/roam.jpg" width="240" alt="漫游 / Roam">
  <img src="docs/screenshots/player.jpg" width="240" alt="正在播放 / Now playing">
  <img src="docs/screenshots/search.jpg" width="240" alt="搜索 / Search">
</p>

## 功能

- **漫游**：Compose Canvas 画的点阵地球（陆地是 Natural Earth 1:110m 轮廓栅格化出的八千多个点）。左右拨动，地球在国家之间飞过去，有惯性和卡位回弹，每过一个国家轻震一下；准星下的国家会换一座可播的电台。拨到两国之间时下方的信号线是杂音，对准时变成干净的载波；电台接通时准星处闪一圈光，播出时从该国发出沿球面弯曲的波纹。「随便一座」时地球会拉远、一路向东扫台直到有台应答。地球跟着正在播的台转；台所在的国家不在表盘上时，地球不动，台名下面标出实际国家。
- **搜索**：热门电台，搜索框左边选按名称、标签或国家搜。默认隐藏最近检查失败的台（`lastcheckok`）；可以只看这台手机连通过的台，也可以对当前列表做一次短超时探测。
- **国家**：国家列表和电台数量，点进去是该国电台。
- **下一站 / 上一站**：下一站从实时目录随机抽一批（连不上时用随包快照），后台先探测好后面三座能连通的，按下去通常马上就有声音。上一站沿本次播放过的台往回走。播放页、迷你播放条、通知、锁屏、耳机、蓝牙 / 车机的上一首、下一首都是这两个动作。「随便一座」就是下一站。
- **续听**：打开应用时，迷你播放条停在上次真正播出过的台，点播放就接着听。应用没运行时（包括重启手机之后），系统媒体控件、耳机或车机按播放也会接着放这座台。
- **正在播放**：台名、图标、国家、标签、码率 / 编码、健康状态、收藏、睡眠定时、分享。电台发了 ICY 曲名时，界面、通知和锁屏都显示当前曲目。
  - 背景是取台标颜色的极光（Android 13+ 用 AGSL 着色器，更早的系统用缓慢漂移的光晕）；台标周围是流动的光环：连接时光点向内聚拢，接通时闪光炸开，播出时光点向外飘散，暂停时静成一个圆。
  - 台标从迷你播放条飞进播放页再飞回去；新曲名和台名换台时像数字收音机一样先乱码再逐字锁定。系统关掉动画时，循环动画都停下。
- **曲目收藏**：曲名下面有心形和搜索两个按钮。心形把这首歌收进「收藏」页的「曲目」栏；搜索可以选网易云音乐、QQ 音乐或 Spotify。
- **分享**：`tuneroam://station/{stationuuid}` 链接。装了应用的手机点开就会播这座台。
- **设置**（漫游页和搜索页右上角的齿轮）：下一站筛选（码率下限、语言、只听 / 不要哪些类型）、音量统一（默认打开）、离线电台清单（自动更新：关闭 / 每天 / 每周（默认）/ 每月，可只在 Wi-Fi 下更新，显示上次更新时间，可立即更新）、崩溃日志（分享或清除）、版本号。
- **后台播放**：Media3 `MediaLibraryService`，通知、锁屏、耳机键、蓝牙 / 车机的 AVRCP 信息。来电或耳机拔出时暂停。
- **浏览树**：收藏、热门、按国家，供车机和系统媒体控件使用。车机等不了太久：有缓存时先用缓存，实时目录 2 秒内回来才替换；什么都没有时最多等 8 秒。
- **电视 / 投影仪**：Android 8.0 起的电视和投影仪（如极米）可以直接装，出现在电视桌面上（带横幅图）。横屏时导航换成左侧竖栏，漫游页和播放页左右分栏。遥控器操作：漫游页一进来就停在地球上，左右键转一站，按住一路转，松开才换台；确定键收听当前台。在各个标签页按返回键先跳到左侧导航栏，再按一次照常返回。输入框要按确定键才弹键盘，路过时不会被键盘困住；收起键盘后上下键离开输入框。睡眠定时的转盘用上下键拨，确定键跳到「开始」。在电视 / 投影仪上按返回键退出会停止播放并关掉后台服务（这类设备没有通知栏和锁屏，退出后没处可停）；按主页键离开时继续播。手机上的后台播放不变。获得焦点的按钮和列表行有一圈信号色描边。手机竖屏的样子不变，横过来也用分栏布局。

## 目录

```
app/sharedLogic/     Kotlin Multiplatform 核心（目前只有 Android 目标）
  core/              应用标识、时间、JSON 配置
  domain/            电台模型、目录接口、筛选、播放策略（PlaybackSession、PlaybackCoordinator、RoamDeck 等）
  data/              Ktor 客户端、随包快照、SQLDelight 存储
  presentation/      ViewModel（界面状态，不含 Compose）
  di/                Koin 模块；平台只提供 HTTP 引擎和数据库驱动
app/androidApp/      Compose 界面、Media3 服务、音量统一、崩溃日志
scripts/             随包电台快照的生成脚本
```

`sharedLogic` 的 `commonMain` 不引用 `android.*` 和 JVM API（时间走 `core/Platform.kt` 的 `epochMillis()`）。Android 专用代码在 `androidMain`（OkHttp、SQLDelight 的 Android 驱动）和 `androidApp`（ExoPlayer、Compose）。

### 分层

分层方式参考了 [ListenUp](https://github.com/ListenUpApp/ListenUp)（AGPL-3.0 的有声书应用），只沿用结构，没有复制源码。

- **模块**：核心在 `app/sharedLogic`，Android 应用是薄的 `app/androidApp`。界面不放进共享模块，因为 iOS 计划用 SwiftUI。共享模块已经带 iOS 目标：`iosMain` 提供 Darwin 引擎的 HTTP 客户端和 SQLDelight 原生驱动；共享代码里做阻塞操作统一用 `core/AppDispatchers.kt` 的 `ioDispatcher`（`Dispatchers.IO` 在 iOS 上要另外导入）。
- **分层**：领域模型与仓库接口、数据实现、共享 ViewModel。界面读仓库和播放状态，不自己拼 HTTP。
- **依赖注入**：Koin。共享模块加一个平台模块（HTTP 引擎、SQL 驱动）。`startDependencyInjection()` 的签名里没有 Koin 类型，留给以后的 Swift 壳；Android 的 `Application` 自己 `startKoin` 并带上 `androidContext`。
- **播放**：编排都在共享的 `PlaybackSession`：起播看门狗、换备用地址、自动换相近台（`SimilarStations`）、下一站 / 上一站（`RoamDeck`）、长时间暂停后回到直播点、睡眠定时（`SleepTimer`），以及播放历史、连通记录和点击计数。`PlaybackCoordinator` 只管单个流的状态（当前地址、起播超时、界面显示什么）。壳要做两件事：实现 `PlaybackEngine`（打开某个地址、暂停、报告引擎状态），把引擎事件（出错、开始播放、暂停、曲名）转给 session；界面通过 `PlaybackCommands` 发播放 / 暂停 / 上一站 / 下一站。Android 的壳是 `RadioLibraryService`（`MediaLibraryService` + ExoPlayer），session 由 Koin 的 `factory` 按引擎和协程作用域创建。
- **本地库**：SQLDelight。收藏和缓存都很小；测试可以用 JDBC 驱动直接在 JVM 上跑，不必装模拟器。

## 实现要点

### 目录和镜像

- `ServerDirectory` 同时探测记住的镜像和内置镜像（`de1`、`de2`），**第一个应答的就用**并记下来；都不应答时才查 `/json/servers`。并发请求共用一次选择。一个请求最多换三台镜像：网络错误或 5xx 换下一台，4xx 直接抛出。被取消的请求不算镜像故障。
- 请求带说明性的 User-Agent（`AppIdentity.USER_AGENT`），播放时调用 `/json/url/{stationuuid}` 记一次点击。
- `OfflineFirstCatalog`：先给出本机缓存（没有缓存时用离线清单），再请求实时目录，成功后写回缓存。热门、国家列表、各国电台会缓存；自由搜索不缓存，离线时在离线清单里搜。离线清单（`FallbackCatalog`）是 App 自己下载过的那份，还没下载过时用随包快照。
- 随包快照（`BundledSnapshotJson.kt`）含大陆、台湾、香港、新加坡的中文台和一部分全球热门，生成方式见「随包电台快照」。
- 接口返回的电台按 uuid 去重。

### 离线清单更新

- `RadioBrowserSnapshot` 在 App 里按和 `scripts/refresh_bundled_snapshot.py` 一样的规则下载离线清单（见「随包电台快照」），两边要一起改。请求失败或不足 100 座时保留原来的清单。
- 下载结果由 `SnapshotStore` 存在目录缓存的 `snapshot` 分组，更新时间记在 `setting` 表，不需要改表。
- 每次下载后，对其中最多 24 座还没测过的中文台做短探测，记进连通记录。这是在 GitHub 上跑脚本做不到的：海外服务器能连上的台，国内不一定连得上。
- Android 上由 WorkManager 周期任务 `SnapshotRefresh` 运行：要求有网络（开了「仅在 Wi-Fi 下更新」时要求不计流量的网络）、电量不低，失败后退避重试，最多三次。设置改了会用 `ExistingPeriodicWorkPolicy.UPDATE` 重新安排。「立即更新」直接在设置页里跑，和后台任务互斥。

### 连通探测

- `KtorStationConnectivity` 只读响应头（`prepareGet { }.execute`）。大多数流忽略 `Range`、永远不结束，读 body 会让能播的台也被判成超时。
- 探测和播放用同一个 `OkHttpClient`（Koin 里的单例，ExoPlayer 用 `OkHttpDataSource`），TLS、重定向和 `ICY 200 OK` 状态行的处理一致，探测通过的台播放器也打得开。
- 探测请求不带 `Accept: application/json`（严格的流服务器可能因此拒绝）。只有 Radio Browser 的接口请求自己加 `acceptJson()`；响应都是手动解析，没有装 `ContentNegotiation`。
- 每座台的连通结果记在本机（`reachability` 表）。搜索页「这台手机连通过」、下一站排序、坏台时的换台都会参考它。

### 播放和备用地址

- `StreamFallback` 生成候选地址：先 `url_resolved`，与 `url` 不同时再试 `url`。空地址丢掉，相同的只试一次。
- `PlaybackCoordinator` 记下当前尝试。引擎报错，或缓冲 12 秒还没开始，就换下一个地址。`PlaybackSession` 每秒把引擎状态报给 `onClock`，超时只由协调器判断，暂停的时间不计入。都失败时状态是 `UNAVAILABLE`。
- 之后 `SimilarStations` 按标签或国家找相近的台，跳过这一轮试过的，优先这台手机连通过的，并做一次短探测。`PlaybackSession` 自动这样换台（最多三次，听众自己换台后重新计数）；播放页的「换一座相近的」也走它。自动换到的台不进「上一站」历史。
- 服务去掉了 seek 命令，`MediaItem` 标成直播，不显示进度条。暂停超过 30 秒再继续，会从直播点重新连接，而不是先放旧缓冲。调音量不会暂停播放。
- 睡眠定时由播放服务倒计时，离开播放页也照样会停；重新设定会取消旧的倒计时。

### 下一站

- `RoamDeck` 管下一站、上一站和预探测。后台保持三座探测连通的台；冷启动时当场最多试三座。离线时预探测最多跑 12 次就停。在这台手机上失败过的台排到后面。
- 牌堆来自 Radio Browser 的 `order=random`，一次取一批，用完再取。
- 播放服务把 ExoPlayer 包在 `RoamingPlayer`（`ForwardingPlayer`）里交给媒体会话，对外提供 next / previous。界面按钮也经过媒体会话，和外部控制走同一条路径。
- 每次取台前对照当前筛选（`RoamFilter`），筛选变了就丢掉预探测好的台（历史保留）；设置页改完筛选会立刻按新条件预探测。只选了一个语言或一个类型时，筛选直接写进随机查询；多选时在手机上筛。码率未知（多为 HLS）的台不会被码率下限挡掉。

### 音量统一

`LoudnessLeveler` 是插进 ExoPlayer 音频输出链的 `AudioProcessor`：

- 按 50 ms 一段测 RMS，用约 3 秒的慢速估计把增益推向约 −18 dBFS，范围 ±12 dB。
- 调低快（6 dB/s）、调高慢（2 dB/s）；提升时按峰值限制，不会削波。
- 约 −50 dBFS 以下当作静音，不参与估计。每个新流从增益 1 开始。
- 只处理 16 位 PCM（ExoPlayer 默认的解码输出），其他格式原样通过。

### 续听、分享、曲目

- `HistoryRepository.latest()` 取最后一座真正播出的台。冷启动时 `PlaybackCoordinator.restore()` 把它显示出来但不连接；已经有台在播时不生效。播放服务实现了 Media3 的 `onPlaybackResumption`，清单里声明了 `android.media.browse.MediaBrowserService`，系统媒体控件才能在应用不在运行时恢复播放。
- 收藏存的是加入时那一刻的电台信息。打开收藏页时 `FavoritesRefresh` 用 `/json/stations/byuuid?uuids=…`（每次最多 100 个）取目录里的最新条目，更新流地址、图标、健康状态等，不改收藏顺序；应用运行期间最多每 6 小时一次，目录连不上时不计数。目录里已经删掉的台保留原来的副本，流地址多半还能用。
- `StationLink` 生成和解析分享链接（只接受合法 uuid）。打开链接时先查收藏，再查 `/json/stations/byuuid/{uuid}`，最后查随包快照。
- 迷你播放条、播放页和打开链接共用一个 Activity 范围的 `PlayerViewModel`，一处的提示另一处也能看到。
- 曲名取自流里的原始元数据（`Player.Listener.onMetadata`，见 `StreamTitles.kt`）：ICY 的 `StreamTitle`，或 HLS 里 ID3 的标题加歌手。不能从 `player.mediaMetadata` 取：ExoPlayer 会用 `MediaItem` 自己的元数据覆盖流里的，而 `MediaItem` 的标题是台名。电台发空的 `StreamTitle` 时清掉曲名；换台时由 `PlaybackCoordinator.begin` 清掉。
- `TrackTitle` 按 ` - ` 拆出歌手和歌名；`titleKey` 是去掉多余空格、转小写后的曲名，表里唯一，所以同一首歌换个台也只存一次。`MusicService` 生成三家的网页搜索地址；装了对应应用并认领了域名时系统直接用应用打开（网易云的地址带 `#` 路由，通常在浏览器打开）。

### 本地数据

- SQLDelight 的表都在 `Catalog.sq`：收藏、目录缓存、国家缓存、连通记录、最近播放（最多 40 条）、镜像记忆、曲目收藏、设置。
- 设置（`AppSettings`）作为一行 JSON 存在 `setting` 表里，加字段只要给默认值；这一行解析不了时按默认设置处理。
- **改表要加迁移**：v0.1.0 起已经有用户装在手机上，覆盖升级不会清数据。现在的表结构是 schema 版本 1（还没有 `.sqm` 文件）。以后每次改表，`Catalog.sq` 改成新结构，同时加一个从旧版本升级的迁移：第一次是 `1.sqm`（1 → 2），之后依次是 `2.sqm`、`3.sqm`……每个迁移都要有测试，确认旧库升级后数据还在。不能只改 `Catalog.sq`，否则老用户手机上的旧表不会变，用到新表或新列时就会出错。

### 崩溃日志

`CrashLog` 把未捕获异常写到应用私有目录 `files/crashes/`，最多保留 5 份，可在设置页分享。不接任何第三方服务。

## 构建和运行

需要 JDK 21 和 Android SDK（compileSdk 37.2）。设置 `ANDROID_HOME`，或在项目根写 `local.properties`：

```
sdk.dir=/path/to/android-sdk
```

调试包：

```bash
./gradlew :app:androidApp:assembleDebug
```

单元测试：

```bash
./gradlew :app:sharedLogic:testAndroidHostTest :app:androidApp:testDebugUnitTest
```

调试 APK 在 `app/androidApp/build/outputs/apk/debug/androidApp-debug.apk`。也可以用 Android Studio 打开仓库直接运行 `androidApp`。首次播放会请求通知权限，否则 Android 13 及以上可能没有媒体通知。很多电台只提供 `http://` 流，因此应用允许明文流量。

CI（`.github/workflows/ci.yml`）在每个 PR 和推到 `main` 时跑单元测试、`assembleDebug` 和未签名的 `assembleRelease`（检查 R8 和资源压缩）。另有一个 macOS 任务把共享模块编译成 iOS 目标（`iosArm64`、`iosSimulatorArm64`），并在 iOS 模拟器上跑 `commonTest`，`commonMain` 里混进只有 JVM 才有的调用时会在这里失败。本地跑：`./gradlew :app:sharedLogic:iosSimulatorArm64Test`（需要 Xcode 和一个 iOS 模拟器运行时）。调试 APK 作为构建产物保留 14 天；测试失败时附上测试报告。

### 改名

- 界面上的名字只用字符串资源 `app_name`：`values/strings.xml`（Tune Roam）和 `values-zh/strings.xml`（随声），不在 Compose 里写死。
- User-Agent 在 `app/sharedLogic/.../core/AppIdentity.kt`。版本号只写在 `gradle.properties` 的 `tuneroam.versionName` 和 `tuneroam.versionCode`：APK 的 `versionName`、`versionCode` 和 `AppIdentity.VERSION`（构建时生成的 `AppVersion`）都从这里来。
- 包名 `app.tuneroam.radio` 写在 `app/androidApp/build.gradle.kts` 的 `applicationId` 和 `namespace`。

### 发布

release 构建打开 R8 混淆和资源压缩（release APK 约 3.6 MB，debug 约 27 MB）。签名信息从仓库根目录的 `keystore.properties` 读取（这个文件和 `*.jks` 已加入 `.gitignore`）：

```
storeFile=release.jks
storePassword=…
keyAlias=tuneroam
keyPassword=…
```

没有这个文件时改从环境变量读取：`TUNEROAM_KEYSTORE`、`TUNEROAM_KEYSTORE_PASSWORD`、`TUNEROAM_KEY_ALIAS`、`TUNEROAM_KEY_PASSWORD`。两处都没有时，`assembleRelease` 照样构建，产出未签名的 APK。第一次生成密钥：

```bash
keytool -genkeypair -v -keystore release.jks -alias tuneroam -keyalg RSA -keysize 4096 -validity 10000
```

密钥丢了就无法再给已安装的用户推送更新，请另外备份。

GitHub Release 由 `.github/workflows/release.yml` 自动发：推一个 `v` 开头的 tag，它会跑单元测试、构建签名的 release APK，然后建一个 Release，附上 `tune-roam-<版本>.apk` 和对应的 `.sha256`，用户从 Releases 页面下载安装。版本号带 `-`（如 `v0.2.0-beta.1`）时标为预发布。tag 必须和 `gradle.properties` 里的 `tuneroam.versionName` 一致，否则直接失败：

```bash
git tag v0.1.0
```

```bash
git push origin v0.1.0
```

第一次用之前，在仓库的 Settings → Secrets and variables → Actions 里加四个 secret：`TUNEROAM_KEYSTORE_BASE64`（`base64 -i release.jks | pbcopy` 得到的内容）、`TUNEROAM_KEYSTORE_PASSWORD`、`TUNEROAM_KEY_ALIAS`、`TUNEROAM_KEY_PASSWORD`。缺任何一个都会让工作流失败，而不是发出一个装不上的未签名 APK。每次发版记得同时调高 `tuneroam.versionCode`，否则已安装的用户无法覆盖升级。

### 随包电台快照

只看会取到哪些台：

```bash
python3 scripts/refresh_bundled_snapshot.py --check
```

重写 `BundledSnapshotJson.kt`：

```bash
python3 scripts/refresh_bundled_snapshot.py
```

App 也会在手机上按同样的规则自己更新这份清单（见「离线清单更新」），随包快照只在第一次下载之前使用。

快照的组成：大陆 50、台湾 25、香港 20、新加坡（只要中文台）15，再加 40 座全球热门。只收上次检查正常、有流地址的台；不足 100 座时脚本拒绝覆盖。`.github/workflows/refresh-snapshot.yml` 每月 1 日运行一次（也能手动触发），快照有变化时开 PR；这需要在仓库的 Settings → Actions → General 里允许 GitHub Actions 创建 PR。

## 下一步

- **iOS**：`sharedLogic` 已经能编译成 iOS 目标并在模拟器上跑测试，还差 SwiftUI 壳和导出给 Swift 的 framework。AVPlayer 实现 `PlaybackEngine`，把缓冲、失败和 ICY 元数据交给 `PlaybackSession`，换台、回退和睡眠定时直接复用。Swift 侧用一个很小的 Flow 桥接把共享 ViewModel 的 `StateFlow` 收成 SwiftUI 状态。CarPlay 复用同一播放核心和浏览结构。
- **国内车机**：HiCar、CarLife 还没接。以后要接时，优先复用现在的库会话浏览树和播放状态。

## 已知限制

- 海外流在中国大陆经常连不上。备用地址、短探测和自动换台能避开一部分死链，解决不了目标服务器本身不可达。随包快照是某一时刻的结果，会过期。
- 「只看这台手机连通过的」在第一次成功播放或探测之前是空的。探测只检查当前列表的前 8 座，每次最多几秒。
- 目前公开可解析的 Radio Browser 镜像主要是 `de1` 和 `de2`（旧的 `nl1`、`at1`、`fi1` 已经不存在）。
- 标签和国家搜索按 Radio Browser 的规则精确匹配，名称是部分匹配；国家也可以填两位代码。漫游表盘用的是目录里的国家全名。
- ICY 曲目名取决于电台是否发送，有的台会把台名写进标题。没有 favicon 的台，通知里没有封面。
- 收藏、最近播放、连通记录和目录缓存只在本机，没有账号同步。
- 音量统一只能边播边测，刚换台的头一两秒仍会偏大或偏小；也不会把一首歌内部的强弱压平。
- 筛选只作用于下一站和随便一座，不作用于表盘选国家和坏台时的自动换台。
- 离线清单要在连得上 Radio Browser 时才能更新；一直连不上就继续用上一次的清单。WorkManager 的周期任务由系统安排，实际运行时间会有偏差。
- 分享链接是自定义 scheme：没装应用的人点开没有反应，有的聊天应用也不识别成链接。换成 https App Link 需要一个应用自己的域名。
- 电视适配只在模拟器（1080p、无触屏、方向键）上测过，没有在真机投影仪上试过。分享按钮在没有分享目标的电视上只会弹出空的选择框。
- Android Auto 只声明了 `automotive_app_desc.xml` 并提供浏览树，没有在实车上验证（中国大陆也不可用）。睡眠定时按墙钟倒计时，服务进程被系统杀掉之后不会再响。

## 许可

代码以 [MIT](LICENSE) 许可发布。下面的第三方内容按各自的许可。

随包电台快照（`BundledSnapshotJson.kt`）和运行时的电台数据来自 [Radio Browser](https://www.radio-browser.info/)，不属于本项目的 MIT 许可范围。

地球的陆地点阵（`ui/fx/LandDots.kt`）由 [Natural Earth](https://www.naturalearthdata.com/) 的 `ne_110m_land` 生成，属于公有领域，生成方式见 `third_party/natural-earth/README.md`。

界面字体是 [Outfit](https://fonts.google.com/specimen/Outfit) 和 [Newsreader](https://fonts.google.com/specimen/Newsreader)，许可证为 SIL Open Font License，文本在 `third_party/fonts/`。
