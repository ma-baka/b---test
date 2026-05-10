# 雾霾探测系统

XDU B测 Android 雾霾探测 APP，基于百度地图定位 + 和风天气 API + Open-Meteo 空气质量。

## 功能

- **百度地图 GPS 定位** — 高精度获取当前省市区域
- **实时天气** — 温度、天气状况、更新时间
- **空气质量** — AQI 圆环 + PM2.5/PM10/O₃/NO₂/SO₂/CO 六项指标
- **7天温度趋势** — 最高/最低温度双线曲线图
- **7天湿度趋势** — 湿度曲线图

## 环境要求

| 工具 | 版本 |
|------|------|
| Android Studio | Hedgehog (2023.1.1) 及以上 |
| Gradle | 8.4 |
| AGP | 8.2.2 |
| JDK | 17 (jbr-17) |
| compileSdk | 34 |
| minSdk | 21 |

## 快速开始

1. Android Studio 打开项目
2. 配置 API Key（见下方）
3. 手机开 USB 调试连接电脑
4. 点 Run 按钮安装运行

## API Key 配置

需注册以下服务并替换 Key：

| 服务 | 文件 | 字段 |
|------|------|------|
| 和风天气 | `MainActivity.java` | `QWEATHER_KEY` / `QWEATHER_HOST` |
| 百度地图 | `AndroidManifest.xml` | `com.baidu.lbsapi.API_KEY` |

- 和风天气：https://dev.qweather.com （免费开发版，获取 API Key 和专属 Host）
- 百度地图：https://lbsyun.baidu.com （Android SDK 类型，需包名 `com.baidu.location.demo` + SHA1）

## 项目结构

```
app/src/main/
├── java/com/baidu/location/demo/
│   ├── MainActivity.java        # 主界面 + API 调用
│   ├── Splash.java              # 启动页 + 权限申请
│   ├── DemoAppLication.java     # 百度 SDK 初始化
│   ├── CheckPermissionsActivity.java
│   ├── Weektime.java            # 日期工具
│   ├── StatusBarUtil.java       # 状态栏工具
│   └── view/
│       ├── ChartUtil.java       # 图表绘制
│       ├── CustomMarkerView.java
│       └── RoundProgressBar.java
├── res/
│   ├── layout/
│   │   ├── activity_main.xml    # 主界面布局
│   │   └── activity_splash.xml  # 启动页布局
│   ├── drawable/                # 图标、背景、样式
│   ├── values/                  # 颜色、字符串、主题
│   └── mipmap/                  # 应用图标
└── AndroidManifest.xml
```

## 数据来源

| 数据类型 | API | 费用 |
|----------|-----|------|
| GPS 定位 | 百度地图 Android SDK | 免费 |
| 实时天气 | 和风天气 v7 | 免费 1000次/天 |
| 7天预报 | 和风天气 v7 | 免费 |
| 空气质量 | Open-Meteo | 免费无需 Key |
