# PyQt5 代码示例仓库 - Code Wiki

> 一个面向 PyQt5 学习者的大型代码示例集合。由多位贡献者（主要作者 Irony）维护，收录了从基础控件、布局管理、线程通信到高级自绘控件、网页嵌入、图表可视化、窗口探测/嵌入等数十个真实可运行的案例。

- 官方站点：https://pyqt5.com / https://pyqt.site
- GitHub 地址：https://github.com/PyQt5/PyQt

---

## 1. 项目整体架构

### 1.1 目录总览

```
workspace/
├── Demo/                      # 综合窗口方案与高级应用示例
│   ├── Lib/                   # 可复用的自定义控件/工具类库
│   │   ├── Application.py     # 单实例应用 (QSingleApplication / SharedApplication)
│   │   ├── FramelessWindow.py # 无边框可拖动、可缩放主窗口基类
│   │   ├── QCursorGif.py      # 动态忙碌光标（图片切换）
│   │   ├── UiNotify.py        # 通知弹窗 UI（pyuic 生成）
│   │   └── __init__.py
│   ├── Data/                  # 资源（图片、光标、级联分类器、字体）
│   ├── FramelessWindow.py     # 无边框主窗口示例
│   ├── FramelessDialog.py     # 无边框圆角对话框
│   ├── WindowNotify.py        # 右下角弹入/弹出通知
│   ├── Notification.py        # 右侧消息通知面板（info/success/warning/error）
│   ├── SingleApplication.py   # 单实例应用示例（进程间通信）
│   ├── EmbedWindow.py         # 将外部 Win32 窗口嵌入到 Qt 容器
│   ├── FollowWindow.py        # 跟随记事本等外部窗口移动
│   ├── ProbeWindow.py         # 探测任意窗口并放大截图查看
│   ├── WeltHideWindow.py      # 窗口靠边自动隐藏
│   ├── AutoRestart.py         # 程序自重启
│   ├── ShowFrameWhenDrag.py   # 拖动时显示边框
│   ├── CustomProperties.py    # 动态属性定义
│   ├── BubbleTips.py          # 气泡提示
│   ├── CircleLine.py          # 背景粒子连线动画
│   ├── FacePoints.py          # 摄像头人脸特征点检测（OpenCV + dlib）
│   ├── QtThreading.py         # Qt 线程使用示例
│   ├── IsSignalConnected.py   # 判断信号是否已连接槽
│   ├── CallVirtualKeyboard.py # 调用系统虚拟键盘
│   ├── VerificationCode.py    # 验证码控件
│   ├── ScreenShotDll.py       # 截图 DLL 调用
│   ├── GifCursor.py           # GIF 动态光标
│   └── requirements.txt
├── PyQtGraph/                 # pyqtgraph 数据可视化示例
│   ├── tools.py               # 自定义坐标轴、ViewBox、ImageExporter 补丁
│   ├── graphAnalysis.py       # 基于 pyqtgraph 的图表分析
│   ├── mouseFlow.py           # 鼠标获取坐标示例
│   └── requirements.txt
├── QtChart/                   # Qt Charts（折线、柱状、饼图、样条…）示例
├── QtDataVisualization/       # QtDataVisualization 3D 柱状/散点/磁力线
├── QtQuick/                   # QtQuick/QML 与 Python 交互示例
├── QtRemoteObjects/           # Qt Remote Objects 进程/主机间 UI/数据同步
├── QThread/                   # QThread 继承 / moveToThread / 线程挂起唤醒
├── QWidget/                   # QWidget 样式测试
├── QProgressBar/              # 自定义进度条（含水波纹）
│   └── Lib/WaterRippleProgressBar.py
├── QLabel/                    # 图片加载、旋转、错位、圆形图、NinePatch…
│   └── Lib/NinePatch.py / QtNinePatch2.py
├── QGraphicsView/             # 场景/图元添加、世界地图绘制
├── QLineEdit/QComboBox/QDateTimeEdit/QSpinBox/QDoubleSpinBox ...
├── QLayout (QVBoxLayout/QHBoxLayout/QGridLayout/QFormLayout/QFlowLayout)
├── QListView/QListWidget/QTreeView/QTreeWidget/QTableView/QTableWidget
├── QMenu/QMessageBox/QSystemTrayIcon/QAxWidget ...
├── QScrollArea/QSplitter/QStackedWidget/QStackedLayout/QMdiArea/QDockWidget ...
├── QPainter/QOpenGLWidget/QPlainTextEdit ...
├── QWebEngineView/QWebView/   # 网页嵌入、拦截请求、Cookie、JS 交互、截图
├── QFont/QFontComboBox/       # 加载自定义字体 & FontAwesome
├── QGraphicsDropShadowEffect/ # 阴影动画
├── QProxyStyle/               # Tab 文字方向自定义样式
├── QSerialPort/               # 串口调试助手
├── QCalendarWidget/QSlider/QScrollBar/ ...
├── Test/                      # 更多实验：C++ 扩展、多进程爬虫、打印预览…
├── Donate/                    # 捐助资源（图片）
├── .github/ISSUE_TEMPLATE/
├── README.md
└── CODE_WIKI.md               # 本文件
```

### 1.2 架构分层

```
┌────────────────────────────────────────────────────────────────────┐
│ 顶层业务 Demo （每个 .py 独立可运行）                                  │
│   FramelessWindow / WindowNotify / CircleLine / FacePoints / ...    │
├────────────────────────────────────────────────────────────────────┤
│ 可复用组件库 Lib                                                    │
│   Demo.Lib.Application     → 单实例、IPC（QLocalSocket）              │
│   Demo.Lib.FramelessWindow → 无边框可拖动主窗口基类                     │
│   Demo.Lib.QCursorGif      → 动态忙碌光标                              │
│   QProgressBar.Lib.WaterRippleProgressBar                           │
│   QLabel.Lib.NinePatch                                              │
│   ...                                                                │
├────────────────────────────────────────────────────────────────────┤
│ 第三方绑定库                                                         │
│   PyQt5 (QtCore/QtGui/QtWidgets/QtNetwork/QtWebEngineWidgets/…)     │
│   pyqtgraph / QtChart / QtDataVisualization / QtQuick                │
│   opencv-python (cv2) / dlib / numpy                                │
│   pywin32 (win32gui / win32con) - Windows 专属                         │
├────────────────────────────────────────────────────────────────────┤
│ 操作系统 / 本地资源                                                  │
│   Windows（多数 demo 依赖 Win32 API / 摄像头 / 虚拟键盘…）             │
│   Linux/macOS（纯 Qt 的示例跨平台）                                   │
└────────────────────────────────────────────────────────────────────┘
```

### 1.3 设计要点

1. **每个 `.py` 文件自包含**：几乎所有示例都自带 `if __name__ == '__main__':` 入口，可直接 `python xxx.py` 运行，方便学习对照。
2. **分层复用（Lib/）**：多个通用控件（如 `FramelessWindow`、`QSingleApplication`）被抽到 `Lib/` 目录，其他 demo 通过模块相对导入复用。
3. **事件驱动 + 信号/槽**：所有 UI 都严格遵循 Qt 事件循环，用 `pyqtSignal` 定义自定义信号（如 `WindowNotify.SignalClosed`）。
4. **定时器（QTimer）驱动动画**：CircleLine、WaterRipple、WindowNotify、Notification 等动画全部基于 `QTimer.timeout` → `update()` 或 `showAnimation()`。
5. **双缓冲自绘（paintEvent）**：所有高级视觉控件（水波纹、无边框、人脸特征、阴影）都在 `paintEvent` 里用 `QPainter` 绘制，启用抗锯齿（`Antialiasing`）。
6. **跨进程交互（Windows）**：EmbedWindow / FollowWindow / ProbeWindow 大量依赖 `pywin32` 的 `win32gui.FindWindow / GetWindowRect / SetParent`，与 Qt 的 `QWindow.fromWinId` 结合实现 HWND 嵌入。

---

## 2. 主要模块职责

| 模块目录 | 职责 | 核心文件 |
|---------|------|---------|
| `Demo/` | 综合窗口方案与高级应用示例（无边框、通知、粒子动画、人脸检测、窗口嵌入/探测…） | `FramelessWindow.py`、`WindowNotify.py`、`Notification.py`、`CircleLine.py`、`FacePoints.py`、`EmbedWindow.py`、`FollowWindow.py`、`ProbeWindow.py` |
| `Demo/Lib/` | 可被其他 Demo 复用的基础控件：单实例应用、无边框主窗口基类、动态光标、通知 UI | `Application.py`、`FramelessWindow.py`、`QCursorGif.py`、`UiNotify.py` |
| `QProgressBar/` | 自定义进度条：Metro 圆形、百分比、水波纹、常规美化 | `Lib/WaterRippleProgressBar.py`、`WaterProgressBar.py`、`MetroCircleProgress.py`、`RoundProgressBar.py` |
| `QThread/` | QThread 的三种常见用法（继承、moveToThread、挂起/唤醒） | `moveToThread.py`、`InheritQThread.py`、`SuspendThread.py`、`WakeupThread.py` |
| `QtChart/` | 基于 `PyQt5.QtChart` 的图表：折线、柱状、饼图、样条、横向/百分比柱状、主题动画、自定义 XY 轴、动态曲线 | `LineChart.py`、`BarChart.py`、`PieChart.py`、`DynamicSpline.py`、`ChartThemes.py`、`CustomXYaxis.py` |
| `QtDataVisualization/` | 3D 柱状、散点、太阳磁场线 | `BarsVisualization.py`、`ScatterVisualization.py`、`MagneticOfSun.py` |
| `PyQtGraph/` | 基于 pyqtgraph 的高性能图表 / 鼠标坐标拾取 / 自定义坐标字符串轴 / 重写 ImageExporter | `graphAnalysis.py`、`mouseFlow.py`、`tools.py` |
| `QWebEngineView/` | 网页嵌入、请求拦截、Cookie 抓取、与 JS 交互、网页截图、按站点区分用户 | `BlockRequest.py`、`GetCookie.py`、`JsSignals.py`、`ScreenShotPage.py`、`SiteDiffUser.py` |
| `QLabel/` | 图片显示、旋转、错位、圆形裁剪、NinePatch 气泡 | `ShowImage.py`、`ImageRotate.py`、`CircleImage.py`、`NinePatch.py` |
| `QGraphicsView/` | 场景/图元添加小部件、世界地图绘制 | `AddQWidget.py`、`WorldMap.py` |
| `QtRemoteObjects/` | RemoteObjects 实现跨进程 UI 同步、Model/View 同步、简单开关示例 | `SyncUi/`、`modelview/`、`simpleswitch/` |
| `QtQuick/` | QML + Python 交互、Flat 风格 QML | `Signals.py`、`FlatStyle.py`、`FlatStyle/Flat/` |
| `QSerialPort/` | 串口调试助手 GUI | `SerialDebugAssistant.py`、`Lib/UiSerialPort.py` |
| `QProxyStyle/` | 自定义 QProxyStyle 修改 Tab 文字方向 | `TabTextDirection.py`、`Lib/TabBarStyle.py` |
| `QListWidget/` | 列表自定义项、可拖拽项、热播列表、折叠控件、信号示例 | `DeleteCustomItem.py`、`DragDrop.py`、`HotPlaylist.py`、`FoldWidget.py` |
| `QTreeWidget/` | 从 JSON 生成树形结构、父节点全选、禁止父节点 | `ParsingJson.py`、`ParentNodeForbid.py`、`testTreeWidget.py` |
| `QTableWidget/` | SQLAlchemy 动态拼接查询、在表格中嵌入自定义控件 | `SqlQuery.py`、`TableWidget.py` |
| `QComboBox/` | 下拉级联（城市联动） | `CityLinkage.py` |
| `QScrollArea/` | 仿 QQ 设置面板 | `QQSettingPanel.py` |
| `QSlider/QScrollBar/QSplitter/` | 点击定位 Slider、美化滚动条、重写分割器手柄 | `ClickJumpSlider.py`、`StyleScrollBar.py`、`RewriteHandle.py` |
| `QStackedWidget/` | 左侧标签切换多页面 | `LeftTabStacked.py` |
| `QMenu/QMessageBox/QSystemTrayIcon` | 多选菜单不关闭、倒计时关闭消息框、自定义图标、托盘图标 | `MultiSelect.py`、`CountDownClose.py`、`CustomColorIcon.py`、`MinimizeToTray.py` |
| `QAxWidget/` | 通过 ActiveX 显示 Office/PDF | `ViewOffice.py` |
| `QFont/` | 加载 FontAwesome 字体并显示图标 | `AwesomeFont.py`、`Lib/FontAwesome.py` |
| `QGraphicsDropShadowEffect/` | 阴影动画效果 | `ShadowEffect.py`、`Lib/AnimationShadowEffect.py` |
| `QPropertyAnimation/` | 属性动画：淡入淡出、右键菜单动画、点阵、页面切换、窗口抖动 | `FadeInOut.py`、`MenuAnimation.py`、`RlatticeEffect.py`、`PageSwitching.py`、`ShakeWindow.py` |
| `QFlowLayout/` | 流布局（自动换行） | `HotPlaylist.py`、`Lib/flowlayout.py` |
| `Test/` | 进阶实验（C++ 修改 PyQt 对象、扩展模块、pyx/c++、多进程爬虫、打印预览、自定义 import、全局热键、网络异步…） | `C++中修改PyQt对象/`、`C和C++扩展/`、`全局热键/`、`自动更新/`、`Network/窗口配合异步Http.py`、`partner_625781186/` |

---

## 3. 关键类与函数说明

### 3.1 `Demo.Lib.Application` — 单实例应用

- 文件：[Demo/Lib/Application.py](Demo/Lib/Application.py)
- 核心类：
  - `SharedApplication(QApplication)`：基于 `QSharedMemory` 实现轻量级单实例判断（仅"是否已有实例"）。
  - `QSingleApplication(QApplication)`：基于 `QLocalSocket/QLocalServer` 实现的**可带消息通知**单实例。
    - 自定义信号：`messageReceived = pyqtSignal(str)` —— 第二个启动的实例通过本地套接字发送消息，第一个实例接收并处理。
    - 关键方法：
      - `isRunning() -> bool`
      - `sendMessage(message, msecs=5000) -> bool`
      - `setActivationWindow(widget, activateOnMessage=True)` / `activateWindow()` —— 收到消息时将主窗口从任务栏激活。
    - 内部：`_socketName = "qtsingleapp-" + appid`，通过尝试连接 socket 确定自己是否"第二个启动"。

### 3.2 `Demo.Lib.FramelessWindow` — 无边框主窗口基类

- 文件：[Demo/Lib/FramelessWindow.py](Demo/Lib/FramelessWindow.py)
- 核心类：
  - `TitleBar(QWidget)`：自定义标题栏
    - 信号：`windowMinimumed / windowMaximumed / windowNormaled / windowClosed / windowMoved(QPoint)`
    - 内部用 Webdings 字体渲染最小化/最大化/关闭图标；支持鼠标拖动（`mousePressEvent / mouseMoveEvent / mouseReleaseEvent`）。
    - `setTitle / setIcon / setIconSize / setHeight(height)` —— 外部配置接口。
  - `FramelessWindow(QWidget)`：主窗口基类
    - 关键行为：
      - `setWindowFlags(… | Qt.FramelessWindowHint)`
      - `setAttribute(Qt.WA_TranslucentBackground, True)` —— 支持自绘圆角与抗锯齿阴影。
      - `setWidget(widget)`：把业务 widget 塞进布局。
      - 重写 `mouseMoveEvent / _resizeWidget(pos)`：识别八个方向（四角 + 四边 + 中间），根据鼠标位置切换 `Qt.SizeHorCursor / Qt.SizeVerCursor / Qt.SizeFDiagCursor…`，计算 geometry 实现拖动改变大小。
      - `showMaximized() / showNormal()`：最大化时去除边界 margin，还原时恢复。
      - `paintEvent`：画一条几乎不可见的白色外框，便于命中边界以拖动/缩放。
    - 常量：`Margins = 5` 四周边界。

### 3.3 `Demo.Lib.QCursorGif` — 动态忙碌光标

- 文件：[Demo/Lib/QCursorGif.py](Demo/Lib/QCursorGif.py)
- 类：`QCursorGif`（Mixin，通常被主窗口继承）
- 关键方法：
  - `initCursor(cursors, parent=None)` —— `cursors` 是一系列图片路径，预加载为 `QCursor(QPixmap(...))` 数组。
  - `startBusy() / stopBusy()` —— 启动/停止内部 `QTimer`，在 `_doBusy()` 中不断以 `QApplication.instance().setOverrideCursor(...)` 切换光标图。
  - `setCursorTimeout(timeout)` —— 修改刷新间隔。
  - `setOldCursor(parent)` —— 记录停止后要还原的光标。

### 3.4 `Demo.WindowNotify` — 右下角动画通知

- 文件：[Demo/WindowNotify.py](Demo/WindowNotify.py)
- 类：`WindowNotify(QWidget, UiNotifyForm)`
  - 自定义信号：`SignalClosed = pyqtSignal()`
  - 关键方法：
    - `setTitle(s) / setContent(s) / setTimeout(t)`：链式配置。
    - `show(title, content, timeout=5000)`：重新从屏幕右下角起点出现。
    - `showAnimation() / closeAnimation()`：使用 `QPropertyAnimation(self, b"pos")`，计算 `_startPos → _endPos`（屏幕右下偏 5px 留出空隙）。
    - `enterEvent / leaveEvent`：鼠标悬停时暂停自动关闭（通过 `_timeouted` 标志），离开后触发 `closeAnimation`。
- 依赖 UI：`Lib/UiNotify.py`（由 `Data/notify.ui` 经 `pyuic5` 生成）。

### 3.5 `Demo.Notification` — 右侧消息通知面板（4 级）

- 文件：[Demo/Notification.py](Demo/Notification.py)
- 核心类：
  - `NotificationIcon`：提供 `Info / Success / Warning / Error / Close` 五种图标（直接用 base64 内嵌的 PNG，避免外部资源依赖）。
  - `NotificationItem(QWidget)`：单个消息卡片
    - `closed = pyqtSignal(QListWidgetItem)` —— 被关闭或超时后抛出。
    - 内置 `QTimer`（`5000 ms`，单次触发），调用 `doClose()` 自动消除。
    - `paintEvent` 自绘圆角白底背景。
  - `NotificationWindow(QListWidget)`：右侧整列通知容器（单例）
    - `_instance` 类属性保证全局唯一。
    - 对外类方法：`info / success / warning / error(title, message, callback=None)` —— 新增一条消息，点击消息内容调用回调。
- 布局：`QListWidget + QListWidgetItem + setItemWidget`，隐藏滚动条与边框，透明背景（`WA_TranslucentBackground`）。

### 3.6 `Demo.FramelessDialog` — 无边框圆角对话框

- 文件：[Demo/FramelessDialog.py](Demo/FramelessDialog.py)
- 类：`Dialog(QDialog)`
  - `setWindowFlags(... | Qt.FramelessWindowHint)` + `setAttribute(Qt.WA_TranslucentBackground, True)`
  - 通过 `QGraphicsDropShadowEffect` 为外层 widget 添加阴影。
  - 内层 widget `objectName = 'Custom_Widget'`，通过 QSS `border-radius: 10px` 实现圆角。
  - 一个 `QPushButton`（用 Webdings 渲染关闭图标）做 accept 操作。
- 大小建议：`sizeHint() -> QSize(600, 400)`。

### 3.7 `Demo.EmbedWindow` — 将外部 Win32 窗口嵌入 Qt

- 文件：[Demo/EmbedWindow.py](Demo/EmbedWindow.py)
- 类：`Window(QWidget)`
  - 流程：
    1. 枚举 Windows 顶层窗口（`win32gui.EnumWindows(self._enumWindows, None)`），列在 `QListWidget` 中，显示 `句柄|父句柄|标题|类名`。
    2. 双击某项后用 `QWidget.createWindowContainer(QWindow.fromWinId(hwnd))` 把该 HWND 包成 Qt widget 再加入布局。
    3. `restore()`：调用 `win32gui.SetParent(hwnd, phwnd)` 归还父窗口；恢复窗口样式（`GWL_STYLE / GWL_EXSTYLE`）并 `ShowWindow`。
- 注意：原注释提醒"归还后窗口无法自动显示可见"，需要重新设置 `WS_VISIBLE` + `SW_SHOW`。

### 3.8 `Demo.FollowWindow` — 跟随外部窗口移动

- 文件：[Demo/FollowWindow.py](Demo/FollowWindow.py)
- 类：`Window(QWidget)`
- 机制：`QTimer(10ms)` 循环调用 `checkWindow()`：
  - `win32gui.FindWindow('Notepad', None)` 找记事本；
  - `win32gui.GetWindowRect(hwnd)` 获取位置；
  - `self.move(rect[2], rect[1])` —— Qt 窗口贴在记事本右侧。
  - 如果记事本被关闭（hwnd 不存在），停止定时器并关闭自己。

### 3.9 `Demo.ProbeWindow` — 任意窗口探测 + 放大截图

- 文件：[Demo/ProbeWindow.py](Demo/ProbeWindow.py)
- 类：
  - `FrameWidget(QWidget)`：全屏透明覆盖层，在 `paintEvent` 中用 `QPen(Qt.red, 4)` 画一个红色矩形框住被检测窗口。
  - `Label(QLabel)`：主交互窗口
    - 鼠标按下后进入"探测模式"：`setCursor(Qt.CrossCursor)`；移动时：
      1. `win32gui.WindowFromPoint(global pos)` 得到光标下的 HWND；
      2. `win32gui.GetWindowRect(hwnd)` 得到窗口矩形，交给 `FrameWidget` 绘制红框；
      3. `QApplication.primaryScreen().grabWindow(0, x, y, w, h)` 截图并在 Label 中放大显示；
      4. `win32gui.GetPixel(GetWindowDC, pos)` 取颜色 → 在角落显示 RGB 与色值。

### 3.10 `Demo.CircleLineWindow` — 粒子+连线动画

- 文件：[Demo/CircleLine.py](Demo/CircleLine.py)
- 类：`CircleLineWindow(QWidget)`
- 核心数据结构：
  - `class Circle`：每个圆有 `x, y, radius, filled('full'|'concentric'|False), color, borderColor, opacity, speedx, speedy, ttl`。
  - `points: List[Circle]` —— 全局粒子数组（`maxCircles * 3` 个）。
- 动画循环：
  - 定时器 `QTimer.timeout -> self.update()`；
  - `paintEvent -> draw(painter) -> renderPoints(painter, points)`：
    - 每个圆：根据 `ttl` 决定是否重新生成一个新的；
    - 每对圆距离 `< linkDist` 则画线（用 `QPainterPath.moveTo/lineTo` + 半透明画笔），视觉上产生"连线粒子"。
  - 参数控制：`radMin/radMax / speedMin/speedMax / maxOpacity / colors / circlePulse`。

### 3.11 `Demo.FacePoints.OpencvWidget` — 摄像头人脸特征点

- 文件：[Demo/FacePoints.py](Demo/FacePoints.py)
- 类：`OpencvWidget(QLabel)`
- 流程：
  1. 若模型文件不存在，启动 `QNetworkAccessManager` 下载 `http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2`，下载完成后 `bz2.decompress` 解压。
  2. 初始化：
     - `dlib.get_frontal_face_detector()` —— 人脸检测；
     - `dlib.shape_predictor(dat)` —— 68 点特征点；
     - `cv2.CascadeClassifier(lbpcascade_frontalface.xml)` —— 快速人脸级联（LBP）；
     - `cv2.VideoCapture(0)` —— 打开默认摄像头。
  3. `QTimer(1000/fps ms)` 触发 `onCapture()`：
     - `cap.read()` 取帧 → `resize / cvtColor(GRAY) / equalizeHist` 预处理；
     - `cascade.detectMultiScale` 快速得到人脸矩形；
     - 对每个人脸用 `dlib.shape_predictor(tmpframe, rect)` 得到 68 点，`cv2.circle(frame, pos, 3, color=(0,255,0))` 画点；
     - `cv2.cvtColor(frame, BGR2RGB)` 转 Qt 可用格式，构造 `QImage(frame.data, w, h, bytesPerLine, QImage.Format_RGB888)` -> `setPixmap`。
  4. `closeEvent` 停止 timer、释放 `cap`，删除 detector/predictor。

### 3.12 `QProgressBar.Lib.WaterRippleProgressBar` — 水波纹进度条

- 文件：[QProgressBar/Lib/WaterRippleProgressBar.py](QProgressBar/Lib/WaterRippleProgressBar.py)
- 类：`WaterRippleProgressBar(QProgressBar)`
- 原理（关键数学）：
  - 正弦曲线 `y = A * sin(ωx + φ) + k`，其中：
    - `ω = 6 * waterDensity * π / width` —— 一个宽度中的周期数；
    - `A = height * waterHeight / 26` —— 振幅；
    - `k = height * percent` —— 垂直基线（百分比决定水位）。
  - 生成两条相位差 `width/2 * A` 的波浪路径 `waterPath1 / waterPath2`，与外轮廓 `bgPath`（矩形或圆角圆）组合绘制。
  - 每 100ms 自增 `_offset += 0.6` 并触发 `update()`，波浪随之移动。
  - 文本：`painter.drawText(rect, AlignCenter, "%d%%" % (value/max*100))`。
- 对外：`setWaterHeight / setWaterDensity / setStyleType(0=圆形,1=矩形)`。

### 3.13 `QThread.moveToThread` — 推荐的线程方式

- 文件：[QThread/moveToThread.py](QThread/moveToThread.py)
- 模式：
  1. 定义 `class Worker(QObject)`，把耗时逻辑放在 `run()`（或任意方法）中，通过 `pyqtSignal` 向主线程发射进度。
  2. 主窗口：创建 `QThread`，`worker.moveToThread(thread)`；把 `thread.started -> worker.run`；`worker.valueChanged -> progressBar.setValue`；`thread.finished -> worker.deleteLater`。
  3. `onStart()` 中 `thread.start()` 启动子线程。
  4. `closeEvent()` 中 `thread.quit()`，如果仍阻塞可 `thread.terminate()`（不推荐）。

### 3.14 `PyQtGraph.tools` — 对 pyqtgraph 的自定义扩展

- 文件：[PyQtGraph/tools.py](PyQtGraph/tools.py)
- 核心：
  - **重写 `ImageExporter.__init__ / widthChanged / heightChanged`**：
    - 原始实现保存时缺少背景色信息，导致透明/错位；通过手动读取 `scene.views()[0].backgroundBrush()` 得到实际背景，注入到 params 中。
    - 通过 monkey-patch（`ImageExporter.__init__ = New__init__`）无需修改 pyqtgraph 源码。
  - `class MyStringAxis(pg.AxisItem)`：
    - 根据传入字典 `xdict = {数值: 显示字符串}` 实现自定义 x 轴标签（常用于"时间序列中文轴"）。
  - `class CustomViewBox(pg.ViewBox)`：
    - 自定义 `RectMode = 3`；
    - 右键点击：`autoRange()`；
    - 拖拽/滚轮保留默认行为。

### 3.15 `QListWidget / QTreeWidget / QTableWidget` — 自定义 Model/View

- 核心模式：所有自定义项都遵循**"创建 Item → 设置大小 → setItemWidget(widget)"** 这条流水线。
- 典型文件：
  - [QListWidget/HotPlaylist.py](QListWidget/HotPlaylist.py)：列表中嵌入图文封面，用于"热播列表"。
  - [QTreeWidget/ParsingJson.py](QTreeWidget/ParsingJson.py)：读 JSON 递归生成树形节点。
  - [QTableWidget/SqlQuery.py](QTableWidget/SqlQuery.py)：把 SQLAlchemy ORM 查询结果渲染到表格。

### 3.16 `QWebEngineView.JsSignals` — Web 与 Python 互通

- 文件：[QWebEngineView/JsSignals.py](QWebEngineView/JsSignals.py)
- 模式：
  - Python 侧：定义一个继承 `QObject` 的桥对象，暴露 `@pyqtSlot` 或 `pyqtSignal`；
  - `QWebEnginePage.javaScriptConsoleMessage` 可拦截 console.log；
  - `view.page().runJavaScript("js_code", callback)` 执行 JS 并拿返回。

### 3.17 `QSerialPort.SerialDebugAssistant` — 串口调试助手

- 文件：[QSerialPort/SerialDebugAssistant.py](QSerialPort/SerialDebugAssistant.py)
- 依赖：`PyQt5.QtSerialPort`
- 功能：选择 COM 口 / 波特率 / 数据位 / 停止位 / 校验，收发字符/Hex，定时发送，保存日志。

### 3.18 `QtRemoteObjects` — 跨进程 UI/数据同步

- 目录：[QtRemoteObjects/](QtRemoteObjects/)
- 三个子示例：
  - `simpleswitch/`：用 `QRemoteObjectHost/Node`，一个进程产生 switch 信号，另一个连接消费。
  - `modelview/`：共享 `QAbstractItemModel` 到另一进程。
  - `SyncUi/`：`WindowMaster` 产生变化 → `WindowSlave` 自动同步（例如滑块值、输入框内容）。

---

## 4. 依赖关系

### 4.1 Python 版本建议

- Python 3.6+（多数示例兼容 3.7/3.8/3.9）
- 部分示例使用了 `python3 -m pip install PyQt5==5.15.x` 之前的老 API（如 `QDesktopWidget`），若在新版本上出现 `DeprecationWarning` 或被移到 `QtGui.QScreen`，可改用新 API。

### 4.2 核心依赖

| 包 | 用途 | 影响范围 |
|----|------|---------|
| `PyQt5` | 基础 GUI 框架，包含 QtCore/QtGui/QtWidgets/QtNetwork… | 全部 |
| `PyQt5-QtChart` 或 `PyQtChart` | 2D 图表 | `QtChart/` |
| `PyQt5-QtDataVisualization` | 3D 可视化 | `QtDataVisualization/` |
| `PyQt5-QtQuick` / `PyQt5-QtQml` | QML/QtQuick 运行时 | `QtQuick/` |
| `PyQt5-QtRemoteObjects` | 远程对象 | `QtRemoteObjects/` |
| `PyQt5-QtWebEngineWidgets` | 嵌入浏览器 | `QWebEngineView/` |
| `PyQt5-QtSerialPort` | 串口 | `QSerialPort/` |
| `pyqtgraph` | 高性能科学绘图 | `PyQtGraph/` |
| `numpy` | 数值计算（水波纹、人脸、3D 数据…） | `Demo/FacePoints.py`、`PyQtGraph/`、`QtDataVisualization/` |
| `opencv-python` (import `cv2`) | 摄像头、人脸检测框、图像预处理 | `Demo/FacePoints.py` |
| `dlib` | 68 点人脸特征点模型 | `Demo/FacePoints.py` |
| `pywin32` (`win32gui`, `win32con`) | Win32 API：FindWindow / GetWindowRect / SetParent / EnumWindows | `Demo/EmbedWindow.py`、`Demo/FollowWindow.py`、`Demo/ProbeWindow.py`、`Demo/CallVirtualKeyboard.py`… **仅 Windows 可用** |
| `sqlalchemy` | ORM 查询 → 表格渲染 | `QTableWidget/SqlQuery.py` |

### 4.3 Demo 目录 requirements.txt 样例

文件：[Demo/requirements.txt](Demo/requirements.txt)

```
pywin32
numpy
dlib
```

> 实际上还需要安装 `PyQt5`、`opencv-python`（示例内写为 `cv2`）。建议在运行前：
>
> ```bash
> pip install PyQt5 opencv-python-headless pywin32 numpy
> # 可选：dlib（编译较久，可直接用 wheel）
> pip install dlib
> ```

### 4.4 依赖图（简化）

```
Demo/* ─► Demo/Lib/* (Application, FramelessWindow, QCursorGif, UiNotify)
       └► PyQt5.QtCore/QtGui/QtWidgets/QtNetwork/QtWebEngineWidgets
Demo/FacePoints.py ─► opencv-python (cv2) + dlib + numpy
Demo/EmbedWindow / FollowWindow / ProbeWindow ─► pywin32 (Win only)
PyQtGraph/* ─► pyqtgraph + numpy
QtChart / QtDataVisualization / QtQuick / QtRemoteObjects ─► 对应 PyQt5 模块
QTableWidget/SqlQuery.py ─► sqlalchemy
```

### 4.5 平台兼容性

| 模块目录 | Windows | macOS | Linux | 说明 |
|---------|---------|-------|-------|------|
| `Demo/EmbedWindow.py` | ✅ | ❌ | ❌ | 依赖 `pywin32` Win32 API |
| `Demo/FollowWindow.py` | ✅ | ❌ | ❌ | 同上 |
| `Demo/ProbeWindow.py` | ✅ | ❌ | ❌ | 同上 |
| `Demo/FacePoints.py` | ✅ | ⚠️ | ⚠️ | dlib 跨平台但需摄像头 |
| `Demo/WindowNotify.py` | ✅ | ✅ | ✅ | 纯 Qt |
| `Demo/FramelessWindow.py` | ✅ | ✅ | ✅ | 纯 Qt |
| `QThread / QtChart / QtDataVisualization / QWebEngineView / QSerialPort / …` | ✅ | ✅ | ✅ | 取决于相应 PyQt 模块是否安装 |

---

## 5. 项目运行方式

### 5.1 环境准备

```bash
# 1) 创建虚拟环境（可选）
python -m venv venv
# Windows:  venv\Scripts\activate
# Linux/Mac: source venv/bin/activate

# 2) 安装核心依赖
pip install --upgrade pip
pip install PyQt5 pyqtgraph numpy opencv-python-headless

# 3) 可选（按示例需求）
pip install pywin32              # Windows 下运行窗口嵌入/跟随/探测示例
pip install dlib                 # 运行人脸特征点 Demo
pip install sqlalchemy           # 运行表格 + ORM 示例
pip install PyQtChart            # 若需要 QtCharts（在某些发行版中作为独立包）
```

### 5.2 运行一个最简单的示例

```bash
cd <仓库根目录>
# 例如，运行一个无边框主窗口 demo
python -m Demo.FramelessWindow
# 或
cd Demo
python FramelessWindow.py

# 运行窗口通知
python Demo/WindowNotify.py

# 运行粒子动画
python Demo/CircleLine.py

# 运行右下角消息面板
python Demo/Notification.py
```

也可以直接进入任意子目录执行其主 py 文件：

```bash
cd QProgressBar
python WaterProgressBar.py

cd QThread
python moveToThread.py

cd PyQtGraph
python graphAnalysis.py
```

### 5.3 运行需要 Win32 / 摄像头 / 串口的示例

- **嵌入外部窗口**：先打开一个记事本或其他窗口，然后运行
  ```
  python Demo/EmbedWindow.py
  ```
  在列表中双击目标窗口即嵌入到 Qt 主界面中。

- **跟随窗口**：
  ```
  python Demo/FollowWindow.py
  ```
  会自动启动一个记事本，Qt 窗口跟随其右上角移动。

- **人脸特征点**：第一次运行时程序会自动下载 `shape_predictor_68_face_landmarks.dat.bz2` 并解压到 `Demo/Data/`；需要本机有摄像头。
  ```
  python Demo/FacePoints.py
  ```

- **串口调试助手**：需要机器有可用 COM 口或虚拟串口对（如 com0com）。

### 5.4 常见问题（FAQ）

1. **`ModuleNotFoundError: No module named 'cv2'`**  
   解决：`pip install opencv-python`（或 `opencv-python-headless`）。

2. **`ImportError: DLL load failed while importing win32gui`**  
   解决：在 Windows 上 `pip install pywin32`，非 Windows 平台无法运行那些使用 `win32gui` 的示例。

3. **`ModuleNotFoundError: No module named 'Lib.xxx'`**  
   解决：请在 `Demo/` 目录下运行脚本，或设置 `PYTHONPATH=.`。示例中的相对导入形式是 `from Lib.FramelessWindow import FramelessWindow`。

4. **`QPixmap/Icon 显示为空`**  
   解决：检查工作目录，确保 `Data/` 资源路径可访问（许多 demo 直接使用相对路径 `Data/xxx.png` 加载图片）。

5. **在高 DPI/4K 屏幕上控件被缩放错乱**  
   解决：在 `app = QApplication(sys.argv)` 前加上  
   ```python
   QApplication.setAttribute(Qt.AA_EnableHighDpiScaling, True)
   QApplication.setAttribute(Qt.AA_UseHighDpiPixmaps, True)
   ```

6. **Qt 版本新旧差异（`QDesktopWidget` 弃用）**  
   老示例中使用 `QApplication.instance().desktop().availableGeometry()` 得到屏幕尺寸，新 Qt 推荐改用 `QGuiApplication.primaryScreen().availableGeometry()`。可在本地替换，或忽略警告继续运行。

---

## 6. 命名与编码约定（从源码推断）

1. **文件命名**：功能名 + `.py`；示例 `FramelessWindow.py`、`WaterProgressBar.py`。
2. **类命名**：大驼峰（`FramelessWindow` / `WindowNotify` / `CircleLineWindow`）。
3. **信号命名**：动词/过去式 + 名词，如 `windowMinimumed`、`messageReceived`、`SignalClosed`。
4. **头部作者注释**：大多数 demo 开头保留作者/邮箱/站点/创建日期等信息。
5. **自绘类必重写**：
   - `paintEvent(self, event)` —— 视觉
   - （可选）`enterEvent / leaveEvent / mousePressEvent / mouseMoveEvent / mouseReleaseEvent / closeEvent` —— 交互
6. **动画通用模式**：
   - `QTimer(self, timeout=self.update)` + `timer.start(interval_ms)`
   - 或 `QPropertyAnimation(self, b"pos"/b"geometry")`（用于窗口属性动画）
7. **单实例模式**：使用类属性 `_instance = None` + 类方法 `_createInstance()`（参见 `NotificationWindow`）。

---

## 7. 扩展方向建议

1. **把 `Demo/Lib/` 打包成一个可分发的 PyPI 包**：抽出 `FramelessWindow / QSingleApplication / QCursorGif / NotificationWindow` 等为独立库，便于其他项目直接 `pip install qt-utils`。
2. **现代化样式**：为 `FramelessWindow` 增加 QSS 主题，支持深浅色模式（跟随系统 `palette().color(QPalette.Window)` 或 QSettings 记忆用户选择）。
3. **跨平台窗口嵌入/探测**：把 `EmbedWindow / FollowWindow / ProbeWindow` 扩展到 Linux（X11 `xwininfo`）与 macOS（`CGWindowListCopyWindowInfo`）。
4. **用 `QWebEngineView` 做轻量混合应用**：已有的 `JsSignals.py` 可作为骨架，扩展出基于 Vue/React 的页面与 Python 业务逻辑结合的混合桌面应用。
5. **数据可视化管线**：用 `PyQtGraph/tools.py` 里自定义轴的经验，做一个从 CSV / Pandas 读取并渲染多图的通用工具。
6. **测试**：目前示例多为"手点即用"，可补齐一些自动化测试（pytest-qt）以保证跨版本兼容。

---

## 8. 文件速查（关键）

| 功能 | 文件 |
|------|------|
| 单实例 + 进程间消息 | [Demo/Lib/Application.py](Demo/Lib/Application.py) |
| 无边框可拖动主窗口基类 | [Demo/Lib/FramelessWindow.py](Demo/Lib/FramelessWindow.py) |
| 无边框主窗口示例 | [Demo/FramelessWindow.py](Demo/FramelessWindow.py) |
| 无边框圆角对话框 | [Demo/FramelessDialog.py](Demo/FramelessDialog.py) |
| 右下角动画通知 | [Demo/WindowNotify.py](Demo/WindowNotify.py) |
| 右侧多级消息面板 | [Demo/Notification.py](Demo/Notification.py) |
| 动态忙碌光标 | [Demo/Lib/QCursorGif.py](Demo/Lib/QCursorGif.py) |
| 窗口嵌入外部程序 | [Demo/EmbedWindow.py](Demo/EmbedWindow.py) |
| 跟随外部窗口 | [Demo/FollowWindow.py](Demo/FollowWindow.py) |
| 探测任意窗口 + 放大截图 | [Demo/ProbeWindow.py](Demo/ProbeWindow.py) |
| 粒子+连线动画背景 | [Demo/CircleLine.py](Demo/CircleLine.py) |
| 摄像头人脸特征点 | [Demo/FacePoints.py](Demo/FacePoints.py) |
| 水波纹进度条 | [QProgressBar/Lib/WaterRippleProgressBar.py](QProgressBar/Lib/WaterRippleProgressBar.py) |
| moveToThread 示例 | [QThread/moveToThread.py](QThread/moveToThread.py) |
| pyqtgraph 自定义轴/补丁 | [PyQtGraph/tools.py](PyQtGraph/tools.py) |

> 其他所有目录基本都是"单文件自包含示例"，可直接按 README 或目录名按字母顺序浏览。
