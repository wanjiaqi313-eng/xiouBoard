# 希米白板 · SeeMeboard

给课堂用的离线 Android 白板：笔迹、16 种教学工具、PPT/PDF 载入，全部塞进一个 6.3 MB 的 APK。不联网，装完就能上课。

- 包名：com.seemeboard · 版本 2.1.4（versionCode 214）· 体积约 6.3 MB
- 支持：Android 5.0+（minSdk 21 / targetSdk 28）· 当前为 debug 签名
- 内核：ParkerEasiNote（MIT）

## 这是什么

希米白板是一个给课堂使用的 Android 白板应用。它没有走"原生绘制 + 大量 Java"的常规路线，而是把完整的白板引擎——笔迹、多页、缩放、框选、PPT/PDF 载入——全部内联进一个 index.html，再用不到 200 行的 WebView 外壳把它包成 APK。

这样做有三个直接好处：离线可用，所有 CSS、JS、图标字体、数学公式字体、PDF 渲染器都以 base64 内联，安装后不发起任何网络请求；一份代码两处跑，同一个 index.html 既能在浏览器里打开，也能作为 APK 资源运行，调试不必每次打包；外壳极薄，MainActivity 只负责全屏 WebView、禁用滚动条与过度滚动、接管文件选择、把返回键先交给页面。

内核基于开源项目 ParkerEasiNote，本项目在其之上重做了外观与交互层：深灰 + 雾蓝配色、底部工具条、二级菜单、左侧栏三套 UI 互斥，画布限定六种深色，控件保证在手机上点得到、够得着。

## 功能

书写：默认笔 / 圆珠笔 / 铅笔三款笔刷，带压感与速度出锋；真橡皮直接删除笔画数据，而不是用底色圆遮盖；手势橡皮用较大接触面积（手掌、拇指侧面）擦除，抬手自动回到笔。

画布：双指缩放（1×–6×）与平移，一键还原视图；六种深色底（#1E1E1E #101418 #14212E #12241C #251A2B #2A2118）；界面恒深色，不做浅色主题，对比度按"看得清但不刺眼"调过。

选择与编辑：矩形框选与套索两种方式；"框到半根线就选整根"，只要选框压到笔画一部分，整条笔画就会被选中；选中后可复制、删除、移动。

多页与授课：翻页、加页，页码、时钟、版本号常显；全屏模式开关、界面缩放 25%–200%；设置持久化到 localStorage。

16 个教学工具：计时器、板中板、随机点名、汉字、拼音、古诗词、几何画板、函数工具、公式编辑、四线三格、音标、英汉字典、听写、化学方程式、3D 星球、思维导图。工具面板从底部工具条展开，高度不够时贴顶并在内部滚动，绝不翻到按钮下方。

文件：载入 PPTX / PDF / 图片作为授课素材，导出图片存档；.ppt（97-2003 二进制格式）不支持，会提示另存为 .pptx。

## 界面约定

画布颜色恒为深色，不做浅色主题；底部工具条、二级菜单、左侧栏同时只允许开一个；面板只在按钮上方展开，不够就限高内部滚动；界面不允许有交互 bug，宁可少做功能，也不能出现点不到、关不掉的情况；返回键必须先收掉最上层浮层（弹窗 → 二级菜单 → 左菜单 → 抽屉 → 工具面板），收无可收才退出。

## 工程结构

AndroidManifest.xml（平铺结构，非 src/main 标准布局）
build.gradle（AGP 4.1.3 + Gradle 6.7.1，仓库走国内镜像）
gradle/wrapper、gradlew
assets/index.html（单文件白板，全部 CSS / JS / 字体内联，约 6.2 MB）
src/com/seemeboard/MainActivity.java（WebView 外壳，约 200 行）
res/mipmap-anydpi-v26（自适应图标）、res/mipmap-*dpi（低版本回退）、res/drawable、res/values
store/icon-512.png（图标源图）

MainActivity 关键点：setOverScrollMode(OVER_SCROLL_NEVER) 堵住下拉刷新与边缘回弹；setDomStorageEnabled(true) 让画布设置能存住；onBackPressed() 先 evaluateJavascript 调页面的 window.__seemeBack()，返回 1 表示浮层已收起，返回 0 才走 canGoBack() 或退到后台；文件选择走 onShowFileChooser，支持多选。

## 构建

需要 JDK 8 或 11、Android SDK（compileSdk 28、build-tools 29.0.2）。

./gradlew assembleDebug
产物：build/outputs/apk/debug/SeeMeboard-debug.apk

Gradle 与 Maven 仓库均已指向阿里云 / 腾讯云镜像，国内网络无需科学上网。工程使用平铺目录，build.gradle 必须显式声明 manifest.srcFile / java.srcDirs / res.srcDirs / assets.srcDirs，否则 AGP 会去找 src/main/AndroidManifest.xml 并报文件不存在。

## 已知限制

P0 笔迹持久化：目前只存设置项，页面与笔画一条不存，杀进程或被系统回收后画布会清空。
P1 Release 签名：当前是 debug 签名，正式分发前需换成自己的 keystore。
P2 APK 体积：MathJax、three.js、pdf.js 全量内联，可按需裁剪。
P2 导出工程：支持导出图片，还不能导出可再次编辑的工程文件。

## 许可

内核来自 ParkerEasiNote，MIT 协议；本仓库的界面覆盖层、WebView 外壳与图标资源同样以 MIT 协议发布。

---

# SeeMeboard

An offline whiteboard for Android classrooms: ink, 16 teaching tools, PPTX/PDF import, all packed into a single 6.3 MB APK. No network required.

- Package: com.seemeboard · version 2.1.4 (versionCode 214) · ~6.3 MB
- Supports: Android 5.0+ (minSdk 21 / targetSdk 28) · currently debug-signed
- Kernel: ParkerEasiNote (MIT)

## What this is

SeeMeboard is a whiteboard app built for classroom teaching on Android. Instead of the usual native drawing plus a lot of Java, the entire whiteboard engine — ink, multi-page, zoom, lasso selection, PPTX/PDF import — is inlined into a single index.html, which is then wrapped into an APK by a WebView shell of fewer than 200 lines.

That brings three concrete benefits. It works fully offline, since every CSS file, script, icon font, math font and the PDF renderer are embedded as base64 and the app makes no network requests after installation. One codebase runs in two places, because the same index.html opens in a desktop browser and ships inside the APK, so iteration needs no rebuild. And the shell stays razor-thin: MainActivity only handles a full-screen WebView, disables scrollbars and overscroll, wires up file selection, and gives the back key to the page first.

The engine is based on the open-source project ParkerEasiNote. This repository rebuilds the look and interaction on top of it: a dark-gray and mist-blue palette, a bottom toolbar, a secondary menu and a left panel that are mutually exclusive, six dark canvases, and controls sized to be reachable on a phone.

## Features

Ink: three brushes — default pen, ballpoint, pencil — with pressure and speed-based tapering; a real eraser that deletes stroke data instead of painting over it; a gesture eraser that erases with a large contact area (palm, thumb side) and returns to the pen on lift.

Canvas: two-finger zoom (1x–6x) and pan with one-tap reset; six dark backgrounds (#1E1E1E #101418 #14212E #12241C #251A2B #2A2118); dark UI only, no light theme, with contrast tuned to be legible without being harsh.

Selection and editing: rectangle and lasso selection; touching any part of a stroke selects the whole stroke; selected content can be copied, deleted or moved.

Pages and presenting: page navigation and insertion with the page counter, clock and version always visible; fullscreen toggle; UI scale 25%–200%; preferences persisted in localStorage.

16 teaching tools: timer, board-in-board, random picker, Chinese characters, pinyin, classical poetry, geometry board, function plotter, formula editor, four-line writing grid, phonetics, EN-CN dictionary, dictation, chemical equations, 3D planets, mind map. The tool panel expands from the bottom toolbar, sticks to the top and scrolls internally when space runs short — it never flips below the button.

Files: import PPTX / PDF / images as teaching material and export the canvas as an image; legacy .ppt (97-2003 binary) is not supported and prompts the user to save as .pptx.

## UI rules

The canvas is always dark and there is no light theme; the bottom toolbar, secondary menu and left panel are mutually exclusive; panels open above their button and scroll internally when space is limited; no interaction bugs — fewer features is acceptable, unreachable or stuck controls are not; the back key must close the topmost overlay first (dialog → submenu → left menu → drawer → tool panel) and only exit when nothing is left to close.

## Project layout

AndroidManifest.xml (flat layout, not the standard src/main tree)
build.gradle (AGP 4.1.3 + Gradle 6.7.1, domestic mirrors)
gradle/wrapper, gradlew
assets/index.html (the whole whiteboard, all CSS/JS/fonts inlined, ~6.2 MB)
src/com/seemeboard/MainActivity.java (WebView shell, ~200 lines)
res/mipmap-anydpi-v26 (adaptive icon), res/mipmap-*dpi (density fallbacks), res/drawable, res/values
store/icon-512.png (icon source)

Notable pieces in MainActivity: setOverScrollMode(OVER_SCROLL_NEVER) blocks pull-to-refresh and edge glow; setDomStorageEnabled(true) keeps canvas preferences across restarts; onBackPressed() calls window.__seemeBack() first, where 1 means the page closed an overlay and 0 falls through to canGoBack() or backgrounding the task; file picking goes through onShowFileChooser with multi-select.

## Building

You need JDK 8 or 11 and an Android SDK with compileSdk 28 and build-tools 29.0.2.

./gradlew assembleDebug
output: build/outputs/apk/debug/SeeMeboard-debug.apk

Gradle and Maven repositories point at Aliyun / Tencent mirrors, so no VPN is needed from mainland China. The project uses a flat directory layout, so build.gradle must declare manifest.srcFile, java.srcDirs, res.srcDirs and assets.srcDirs explicitly, otherwise AGP looks for src/main/AndroidManifest.xml and fails.

## Known limitations

P0 ink persistence: only preferences are stored; pages and strokes are not, so the canvas is lost when the process is killed.
P1 release signing: currently debug-signed; ship with your own keystore.
P2 APK size: MathJax, three.js and pdf.js are inlined in full and could be trimmed.
P2 project export: image export works, but there is no re-editable project file yet.

## License

The engine comes from ParkerEasiNote under MIT; the UI overlay, WebView shell and icon assets in this repository are released under MIT as well.
