# Young's Modulus Optical Measurement Instrument

> **许可证变更 · MITNC-1.0**　从本版起，指定离线 C# 程序、教学仿真和维护测试中的自有实现由 Apache-2.0 调整为 MITNC-1.0。本次变更不含团队成果、历史报告和提取图文、其他贡献者的代码、厂商文件及图标。 [许可全文](LICENSES/LicenseRef-MITNC-1.0.txt) · [范围清单](LICENSE_SCOPE.md)
>
> **Licence change · MITNC-1.0**  This release changes the licence from Apache-2.0 to MITNC-1.0 for the maintainer’s implementation in the listed offline C# application, teaching simulation and tests. This change excludes team materials, reports and extracted content, other contributors’ code, vendor files and icons. [Licence](LICENSES/LicenseRef-MITNC-1.0.txt) · [Scope](LICENSE_SCOPE.md)

**The serial port just delivered 1,000 bytes. Is a new CCD trace ready?**

One frame takes 3,648 bytes. [The maintenance test](tests/Maintenance.Tests/Program.cs#L18-L34) feeds the buffer 1,000, checks that it returns no frame, then sends the remaining 2,648 and verifies every byte in order. It also checks what happens when two frames arrive together. The [buffer](app/YoungsModuleTest/Maintenance/CcdFrameBuffer.cs) assumes a known frame boundary. The headerless stream gives it no automatic way to resynchronize after a lost byte.

[中文说明](#中文说明) · [Read the test](tests/Maintenance.Tests/Program.cs) · [Trace a frame](docs/csharp-implementation-pseudocode.md) · [Try synthetic data](#without-hardware) · [Team roles](docs/contribution-scope.md)

The Windows application plots intensity, locates the dark region, records the applied load and optical width, and exports readings for analysis. I helped develop the measurement method and designed the offline desktop workflow and prototype. Implementation involved substantial AI assistance.

The instrument was our team entry, **Optical Improvement and Remote Pre-Lab Device for Young's Modulus Measurement**, in the 11th National Undergraduate Physics Experiment Competition (2025). It received **Third Prize**. The project explored both a folded optical path and a slit/laser/CCD measurement route.

![Instrument overview](docs/assets/instrument-overview.jpg)

The application is written in C# with WinUI 3. The Python examples were added later and run without an instrument. 丁庆祥's online pre-lab application is a separate contribution and is not included here.

## Start Here

- **Try the processing example:** run the Python commands below.
- **Use the Windows application:** follow the [operation guide](docs/software-operation-guide.md).
- **Read the implementation:** see the [architecture](docs/software-architecture.md), [data formats](docs/measurement-data-flow.md), and [C# pseudocode](docs/csharp-implementation-pseudocode.md).
- **Understand the instrument:** read the [measurement principle](docs/physics-model.md) and browse the [project images](docs/visual-supplement.md).

### Without Hardware

With the .NET 10 SDK, run `dotnet run --project tests/Maintenance.Tests/Maintenance.Tests.csproj` to check the production buffer and file handling on a computer without a CCD.

#### Python examples

Requires Python 3.10 or later; no third-party packages are needed.

```sh
python simulations/simulated_ccd_reader.py
python simulations/uncertainty_budget.py
python -m unittest discover -s tests -p "test_*.py"
```

On systems where Python is named `python3`, use that command instead. The output is generated from synthetic inputs, not experimental results. To create a CSV for offline import:

```sh
python simulations/simulated_ccd_reader.py --csv synthetic-ccd.csv
```

The command refuses to overwrite an existing file.

### Build on Windows

The app targets .NET 9, Windows SDK 10.0.26100.0 and Windows App SDK 1.7. Use Visual Studio with WinUI tooling, or a Windows command-line environment with the corresponding SDKs. From the repository root:

```powershell
dotnet restore app/YoungsModuleTest/YoungsModuleTest.csproj -p:Platform=x64 -r win-x64
dotnet build app/YoungsModuleTest/YoungsModuleTest.csproj -c Debug -p:Platform=x64 -r win-x64 --no-restore
```

Open `app/YoungsModuleTest/YoungsModuleTest.sln` to run and debug the packaged application. Building it does not install the package or verify a connected instrument. See [compatibility and tests](docs/compatibility.md) for the tested configurations.

## Current Limits

The title-bar stop button **stops and locks software CCD acquisition**. It is not a hardware emergency stop. Unlocking does not reset the instrument or restart collection. Use the instrument's physical controls to remove power or unload the wire.

The Theory, Calibration and System Check pages are placeholders. The least-squares calculation remains in the source, but its numerical result display is disabled in this edition. Camera photographs are saved separately; complete photo-and-parameter restoration from experiment records is unfinished.

Before recording, verify that the displayed trace belongs to the current load. The last trace survives a stop and can also come from an imported file. The TXT report copies the interface labels, including placeholders, even when the saved JSON holds a fitted value.

The measurement rule and default parameters come from a particular optical setup. Check the waveform and calibrate your own instrument before interpreting a width as wire deformation.

## Project Documents

The original, reviewed team documents are retained alongside the maintained software guide:

- [仪器讲解.docx](docs/source-materials/仪器讲解.docx): instrument design, principle and experiment procedure.
- [程序操作.docx](docs/source-materials/程序操作.docx): original software guide, including planned features.
- [演讲版本.pptx](docs/source-materials/演讲版本.pptx): presentation deck.

For what the current code actually implements, use the Markdown guide. [Maintenance notes](docs/maintenance.md) identify the preserved source snapshot and later fixes.

## Source Versions

| Commit | What it preserves |
|---|---|
| `a3abf30` (2026-05-22) | First public repository snapshot. |
| `3a8a006` (2026-07-17) | Last published version before the September maintenance changes. |
| `64a4f33` (2026-09-08) | Source used in the [acquisition and fitting walkthrough](docs/csharp-implementation-pseudocode.md). |
| `main` | Maintained code, tests and operating documentation. |

Earlier versions remain in the Git history. Use the hosting platform's commit history to browse a snapshot or inspect a change, or run `git diff 3a8a006 HEAD` locally to compare the pre-maintenance version with your checkout. See [maintenance notes](docs/maintenance.md) for the scope and test results of the September changes.

The first public snapshot is the repository as first published, not an untouched competition submission. Some historical descriptions have since been corrected; use the current operation guide when working with the instrument.

## Team

The project was completed under the guidance of 吴建海 and 宇霄.

| Member | Contribution |
|---|---|
| 丁庆祥 | Online pre-lab and remote-learning software, maintained separately. |
| 朱兆兴 | Mechanical structure. |
| 田秉卓 | Offline C# application, measurement-principle design, and repository maintenance. |
| 郭智美 | Measurement-principle design and data processing. |
| 赵思梦 | Measurement-principle design and data processing. |

## Maintenance and contributions

The maintainer has limited time and uses AI tools for maintenance and occasional refactoring. Bug reports, fixes, tests, documentation and other useful improvements are welcome through issues and pull requests. The maintainer aims to review contributions and prioritize changes that fit the project and are easy to verify. Tests and improvements to the maintained version are welcome. Separate simulations, software tests and hardware results, and preserve the original reports and team credits. There is no fixed review or release schedule, and not every pull request can be merged.

## License

Read [LICENSE_SCOPE.md](LICENSE_SCOPE.md) and [NOTICE](NOTICE) for the scope of Apache-2.0 and team-owned materials. Third-party CCD tools and drivers keep their own terms; see [vendor tools](docs/vendor-tooling-notes.md).

---

## 中文说明

[从串口到拟合的逐步伪代码](docs/csharp-implementation-pseudocode.md#中文导读) · [测量与文件格式](docs/measurement-data-flow.md) · [操作说明](docs/software-operation-guide.md)

**串口先送来 1,000 字节，能画一条新的 CCD 曲线了吗？**

这台仪器的一帧有 3,648 字节。维护版的[小测试](tests/Maintenance.Tests/Program.cs#L18-L34)先确认此时取不到一帧，再送入余下 2,648 字节，逐个核对顺序。协议没有帧头，这套方法需要从正确边界开始接收。测试覆盖分批到达和一次收到两帧的情形，丢字节后的自动重同步仍是另一个问题。

我参与了测量原理设计，负责线下上位机流程和原型设计，实现过程中有大量 AI 协作。[团队分工](docs/contribution-scope.md)列出了其他成员的工作。上面的测试属于后续软件维护，Python 示例使用合成数据。

这是杨氏模量实验仪的 Windows 配套程序：从线阵 CCD 串口读取光强数据，显示波形和暗区边界，记录载荷与光学宽度，并导出数据。

我们以“杨氏模量测量实验的光学改进及远程预习装置”参加了 2025 年第十一届全国大学生物理实验竞赛，获**三等奖**。仪器包含光路折叠和狭缝、激光、线阵 CCD 两条测量思路。本仓库收录的是线下 C# / WinUI 3 程序；丁庆祥负责的在线预习软件不在这里。

**没有设备也可以先试。** 上面的 Python 命令只需要标准库，会生成一帧合成暗区信号，按 C# 的平滑和阈值规则计算边界。它是后加的讲解示例，不是比赛时的控制程序，也不包含实测结果。

**连接设备前先读[操作说明](docs/software-operation-guide.md)。** 软件停止按钮只停止并锁定 CCD 采集，不负责设备断电、机械卸载或硬件复位。解除锁定后还需要手动开始采集。

**记录前请先确认曲线与本次载荷相符。** 停止采集后旧帧仍在，也可以导入离线帧。即使 JSON 中已保存拟合值，TXT 仍会复制界面的占位文字。

目前原理、校准和系统体检页面仍为预留页；拟合计算保留，但这一版没有开启数值结果显示。原始 Word/PPT 原样保留，当前实现以 Markdown 说明和源码为准。运行条件与验证范围见[兼容性说明](docs/compatibility.md)，后续修复见[维护记录](docs/maintenance.md)。

**旧版本保留在 Git 历史中。** 在平台的提交记录中可以查看首次公开版本 `a3abf30`、此次维护前的版本 `3a8a006`，以及后续修复的 diff；本地也可以用 `git diff 3a8a006 HEAD` 比较。无需另外保存一份旧代码。“首次公开”指仓库第一次发布时的内容，不等同于未经整理的比赛原件；使用设备时请以当前操作说明为准。

## 维护与贡献

维护者时间有限，会借助 AI 工具按需维护和重构。欢迎通过 Issue 反馈问题，也欢迎提交修复、测试、文档等改进 PR。维护者会尽量审阅，优先合并符合项目方向、便于验证的改进。请将改动限定在维护版。请区分仿真、软件测试和实机结果，并保留历史报告及团队署名。回复和发布没有固定时间，也无法保证每个 PR 都会合并。
