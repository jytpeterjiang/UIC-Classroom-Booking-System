# UIC Classroom Booking System

UIC FOC 课程 **AKFOC** 小组 Project — 教室预订系统。

提供 **Qt GUI** 和 **纯 C CLI** 两个版本，功能一致，数据互通。

## 工作流

登录 → 选择日期 → 选择时间段 → 输入教室容量 → 查找可用教室 → 确认预订

## 直接运行（Windows）

进入 `boxed-program/` 目录，双击 `UIC-Classroom-Booking-System.exe` 即可。

运行前确保目录下存在 `account.txt` 和 `classroom_info.txt`（已打包在内）。

## 从源码构建

### 依赖

- CMake ≥ 3.16
- Qt 5 或 Qt 6（Widgets 模块）
- C 编译器（仅 CLI 版本）

### GUI 版本（Qt）

```bash
cmake -B build -DCMAKE_PREFIX_PATH=/path/to/Qt
cmake --build build
```

### CLI 版本（纯 C）

```bash
cd cli
cmake -B build
cmake --build build
```

## 数据文件

| 文件 | 用途 |
|---|---|
| `account.txt` | 用户凭据（用户名 密码，每行一条） |
| `classroom_info.txt` | 教室及容量（教室名 容量，每行一条） |
| `{教室名}_bookings.txt` | 预订记录（运行时自动生成） |

## 项目结构

```
AKFOC_UI/
├── src/                  # Qt GUI 源码（C++） + 数据文件
│   ├── main.cpp
│   ├── mainwindow.h/cpp/ui
│   ├── authenticator.h/cpp
│   ├── classroomsearcher.h/cpp
│   ├── bookingrecorder.h/cpp
│   ├── dateselector.h/cpp
│   ├── timeslotselector.h/cpp
│   ├── account.txt
│   └── classroom_info.txt
├── cli/                  # CLI 版本源码（纯 C） + 数据文件
│   ├── main.c
│   ├── auth.h/c
│   ├── classroom_search.h/c
│   ├── booking_record.h/c
│   ├── date_selection.h/c
│   ├── timeslot_selection.h/c
│   ├── CMakeLists.txt
│   ├── account.txt
│   └── classroom_info.txt
├── resources/            # 图片、图标等 Qt 资源
├── boxed-program/        # 打包的可执行文件（开箱即用）
├── CMakeLists.txt
└── README.md
```
