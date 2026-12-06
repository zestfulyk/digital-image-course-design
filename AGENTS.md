# 项目与代理协作说明

## 项目目标

本项目是数字图像处理课程设计，使用 **Python** 开发。通过摄像头输入视频，识别用户手指动作，将动作转换为模拟键盘输入，用于控制 4K（四轨）音游。

课程设计需要图形界面。用户已提出的界面功能包括：

- 自定义四个轨道的按键绑定。
- KeyRain：暂按内置四轨按键雨理解，显示按下、松开及按住时长；用户尚未确认是否指某个现成软件。

最终希望支持四指独立输入、单点、连点、多键同时按下和长按。优先完成稳定、可演示的基础功能，实际延迟和可支持的谱面速度需要实测。

## 技术路线与待定事项

- OpenCV：摄像头采集、画面处理及可视化。
- MediaPipe Hand Landmarker：获取双手的手部关键点，每只手 21 个关键点。
- 自行实现：动作特征、个人标定、按下/松开状态机、防抖、四轨映射、键盘输出、界面和 KeyRain。
- 使用新版 `mediapipe.tasks.vision.HandLandmarker` 接口，不混用旧教程中的 `mp.solutions.hands`。
- 推荐但尚未由用户最终确认的方案：左手中指、左手食指、右手食指、右手中指分别控制四轨，以弯曲表示按下、伸直表示松开；默认键位可考虑 D/F/J/K。
- 界面推荐 PySide6，但尚未定稿或安装。键盘模拟库/Windows 输入接口也尚未选定。
- 目标音游、摄像头摆放、最终动作规则，以及老师是否允许关键点模型，仍待明确。不得把讨论中的建议写成已完成或已确定的功能。

## 当前进度（2026-12-06）

- 已创建项目虚拟环境 `.venv`。
- 已安装 OpenCV、MediaPipe 及其依赖。
- 用户已执行 `import mediapipe as mp; print(mp.__version__)`，成功输出 `1.3.0`。
- 已下载官方模型 `models/hand_landmarker.task`，本地大小为 **7,819,105 字节**。
- 模型尚未通过 Hand Landmarker 实际加载验证；摄像头识别也尚未测试。
- 尚未编写应用程序、界面、动作判断或键盘输出代码；目前不存在 `main.py` 等业务入口。
- 根目录有此前安装中断残留的 `pip-*` 临时目录，它们不是项目源码。不要将其纳入模块结构或依赖文件；清理前确认不属于正在运行的安装，不要误删 `.venv` 或模型。

## 本机环境

- 系统：Windows。
- 终端：PowerShell。
- 项目根目录：`D:\mycode\数字图像处理课程设计`。
- Python：**3.14.3，64 位**，来自现有 `.venv/pyvenv.cfg`，不是前期建议的 Python 3.11。
- 基础解释器：`C:\Users\d7170\AppData\Local\Python\pythoncore-3.14-64\python.exe`。
- 项目解释器：`D:\mycode\数字图像处理课程设计\.venv\Scripts\python.exe`。
- 当前代理终端未找到 PATH 中的 `python` 或 `py`；不要依赖全局命令，也不要调用其他附带运行时替代项目环境。

已根据本地安装元数据核对的主要版本：

| 包 | 版本 |
| --- | --- |
| pip | 25.3 |
| mediapipe | 1.3.0 |
| numpy | 2.5.5 |
| opencv-python | 5.1.0.95 |
| opencv-contrib-python | 5.1.0.95 |
| matplotlib | 3.11.2 |

当前同时安装了 `opencv-python` 和 `opencv-contrib-python`，两者提供相同的 `cv2` 命名空间。MediaPipe 当前依赖后者；后续整理依赖时应统一保留一种。若移除其中一个，需要修复/重装保留的包并验证 `import cv2`，不能假定卸载后共享文件仍然完整。本次仅记录现状，不自动修改环境。

## 代理运行 Python 的规则与命令

**始终在项目根目录使用 `.venv\Scripts\python.exe`。无需激活虚拟环境。** 安装依赖使用该解释器的 `-m pip`，不要直接使用 `pip`、`python` 或 `py`。

以下均为 PowerShell 命令：

```powershell
# 查看实际解释器与版本
.\.venv\Scripts\python.exe -c "import sys; print(sys.executable); print(sys.version)"

# 验证核心包导入
.\.venv\Scripts\python.exe -c "import cv2; import mediapipe as mp; print('OpenCV:', cv2.__version__); print('MediaPipe:', mp.__version__)"

# 查看依赖与依赖一致性
.\.venv\Scripts\python.exe -m pip list
.\.venv\Scripts\python.exe -m pip check

# 运行脚本：替换为实际存在的文件；目前尚无 main.py
.\.venv\Scripts\python.exe .\main.py
```

如果工作目录不在项目根目录，使用绝对路径并保留 PowerShell 的调用运算符 `&`：

```powershell
& 'D:\mycode\数字图像处理课程设计\.venv\Scripts\python.exe' -m pip list
```

需要安装新依赖时，使用下面形式，将 `<包名>` 替换为实际依赖；不要原样执行占位符：

```powershell
.\.venv\Scripts\python.exe -m pip install <包名>
```

当前项目和代理环境均使用 Windows 路径，不使用 Bash 的 `source`、`bin/activate` 或 Linux Python 路径。IDE 的项目解释器同样选择 `.venv\Scripts\python.exe`。

## 代理沙箱与已知问题

- 当前代理可写项目目录，其他路径的权限取决于会话沙箱配置；网络也可能受限，不把当前权限视为永久配置。
- 先前代理在沙箱内运行 `.venv\Scripts\python.exe` 时，曾因无法访问基础 Python 安装目录而出现 `did not find executable`；读取基础解释器路径也曾报告访问被拒绝。在获准的沙箱外只读检查中，解释器可正常运行。遇到此情况先判断访问限制，不要直接认定 Python 已被删除或重建 `.venv`。
- 若确因沙箱导致执行或网络失败，按当前工具权限机制申请相应权限，说明具体访问原因，不绕过审批。
- `Get-CimInstance` 读取进程详情也曾被沙箱拒绝。不要仅凭风扇声或累计 CPU 用时判定安装正常。
- 用户导入 MediaPipe 时曾出现 Matplotlib 字体缓存权限提示：无法写入 `C:\Users\d7170\.matplotlib` 中的字体缓存/锁文件；但导入及版本输出成功。此提示不能当作 MediaPipe 安装失败。
- 如该缓存提示影响后续使用，可在当前进程中将 `MPLCONFIGDIR` 指向项目内可写目录后再导入；不要为此改动系统目录权限。例如：

```powershell
New-Item -ItemType Directory -Force .\.cache\matplotlib | Out-Null
$env:MPLCONFIGDIR = Join-Path (Get-Location).Path '.cache\matplotlib'
.\.venv\Scripts\python.exe -c "import mediapipe as mp; print(mp.__version__)"
```

## 下载与安装经验

- 目前 pip 使用的镜像地址为 `https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple`，以实际 pip 配置为准。
- 曾出现 MediaPipe 安装包下载到 100% 后长时间无输出、高 CPU 的情况，具体根因尚未确认。使用下列命令后，用户已安装成功：

```powershell
.\.venv\Scripts\python.exe -m pip install mediapipe --no-cache-dir --only-binary=:all: -v --timeout 30 --retries 1
```

- 已安装成功时不要重复执行安装；遇到新问题先检查日志、当前进程、导入结果和依赖状态，不要盲目降级 Python 或依赖。
- 手部模型是独立文件，不通过 pip 安装。官方来源：
  `https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`
- 模型当前已存在，不需要重复下载。此前代理访问该地址曾超时，用户随后下载成功；pip 镜像不影响这个地址的访问。

## 建议实施顺序与质量要求

1. 创建最小测试程序，验证模型加载、摄像头采集和双手关键点显示。
2. 验证四根手指独立动作特征，再实现个人标定和带不同按下/松开阈值的状态机。
3. 实现模拟键盘输出，测试单点、多押、连点和长按，以及目标音游接收兼容性。
4. 实现图形界面、键位绑定、配置保存和 KeyRain。
5. 测量误触、漏触、处理耗时与端到端延迟，形成课程报告和演示材料。

- 每根手指维护独立按下状态，只在状态变化时产生 KeyDown/KeyUp，不能每帧重复发送一次按键。
- 停止控制、关闭程序、识别异常或手部丢失时，要按设计可靠释放相关按键，避免卡键。
- 键盘输出应有明确的启用/停止状态，普通识别预览不要自动输出按键。
- KeyRain 根据最终按键状态绘制，准确反映按住时长。
- 摄像头/识别处理与 UI 更新合理分离，避免阻塞界面。
- 模型路径基于脚本/项目位置解析，避免依赖启动时的偶然工作目录。
- 验证应与当前改动匹配；模型加载成功、摄像头成功和游戏实测成功是不同结论，分别记录。
- 使用中文与用户沟通。用户明确希望先规划再决定实现；后续遵循当次要求，不因文档列出路线就一次性实现全部功能。
- 后续环境或决策发生变化时更新本文；不把尚未验证的功能写成已完成。
