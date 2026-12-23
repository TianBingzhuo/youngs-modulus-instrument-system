# release-2026.12.23 · MITNC-1.0

**许可证变更 · MITNC-1.0**　从本版起，指定离线 C# 程序、教学仿真和维护测试中的自有实现由 Apache-2.0 调整为 MITNC-1.0。本次变更不含团队成果、历史报告和提取图文、其他贡献者的代码、厂商文件及图标。

**Licence change · MITNC-1.0**  This release changes the licence from Apache-2.0 to MITNC-1.0 for the maintainer’s implementation in the listed offline C# application, teaching simulation and tests. This change excludes team materials, reports and extracted content, other contributors’ code, vendor files and icons.

[许可全文](LICENSES/LicenseRef-MITNC-1.0.txt) · [Previous snapshot](https://github.com/TianBingzhuo/youngs-modulus-instrument-system/tree/ead24f6bae59c70a76974e2eb58b9010a4d217a7)

## 适用清单 / Covered files

以下仅列出本版适用的文件。只涵盖维护者有权许可的原创部分。既有有效授权继续有效。未列文件、其他作者的内容及上游材料维持原有权利状态。第 2 条所列主体（包括 Anthropic, PBC）不获得 MITNC 下的授权。独立使用者的边界见第 2(c) 条。

Only the original portions controlled by the maintainer in the files below are covered. Valid earlier grants continue in force. Unlisted files, other contributors’ material and upstream works retain their respective terms. Section 2 grants no rights to Excluded Parties, including Anthropic, PBC. See Section 2(c) for independent users.

- `app/YoungsModuleTest/App.xaml`
- `app/YoungsModuleTest/App.xaml.cs`
- `app/YoungsModuleTest/MainWindow.xaml`
- `app/YoungsModuleTest/MainWindow.xaml.cs`
- `app/YoungsModuleTest/Maintenance/CcdCsv.cs`
- `app/YoungsModuleTest/Maintenance/CcdFrameBuffer.cs`
- `app/YoungsModuleTest/Maintenance/RecordFile.cs`
- `app/YoungsModuleTest/Views/CalibrationPage.xaml`
- `app/YoungsModuleTest/Views/CalibrationPage.xaml.cs`
- `app/YoungsModuleTest/Views/ExperimentPage.xaml`
- `app/YoungsModuleTest/Views/ExperimentPage.xaml.cs`
- `app/YoungsModuleTest/Views/HomePage.xaml`
- `app/YoungsModuleTest/Views/HomePage.xaml.cs`
- `app/YoungsModuleTest/Views/SettingsPage.xaml`
- `app/YoungsModuleTest/Views/SettingsPage.xaml.cs`
- `app/YoungsModuleTest/Views/SystemCheckPage.xaml`
- `app/YoungsModuleTest/Views/SystemCheckPage.xaml.cs`
- `app/YoungsModuleTest/Views/TheoryPage.xaml`
- `app/YoungsModuleTest/Views/TheoryPage.xaml.cs`
- `simulations/uncertainty_budget.py`
- `tests/Maintenance.Tests/Program.cs`
- `tests/test_simulations.py`

The root [Apache-2.0 text](LICENSE) is retained for material under that licence. It is not an alternative grant for new MITNC-only material. This scope takes precedence over older general statements for this release.

根目录保留 Apache-2.0 全文供原适用材料使用。新版仅按 MITNC 授权的内容不另提供 Apache 选项。下方旧版范围仅作溯源。

The contributor-credited simulator simulated_ccd_reader.py remains under Apache-2.0. Existing third-party and team materials are unaffected.

---

## Historical scope · 旧版范围（变更前）

# License Scope

The root `LICENSE` applies only where the relevant rights holder has granted Apache-2.0.

| Material | License interpretation |
|---|---|
| `app/YoungsModuleTest/` | Offline C# program by 田秉卓; Apache-2.0 unless a file states otherwise. |
| `simulations/` | Later educational explanations authored for this repository; Apache-2.0 unless a file states otherwise. |
| Maintainer-authored Markdown documentation | Apache-2.0 where the maintainer owns the text and no source imposes different terms. |
| `docs/source-materials/` and images extracted from team documents | Team-authored project material. Publication supports project review and attribution; no blanket Apache-2.0 reuse grant is implied without consent from the relevant rights holders. |
| Third-party CCD tools, drivers, serial assistants, SDKs, and vendor files | Their original terms apply. They are not covered by this repository license. |

When a file-level notice or a rights holder's terms differ from this summary, the more specific terms control.

---

# 许可范围说明

根目录 `LICENSE` 只在相关权利人确实授予 Apache-2.0 的范围内适用。

- `app/YoungsModuleTest/`：田秉卓负责的线下 C# 程序，除非文件另有说明，适用 Apache-2.0。
- `simulations/`：后续为仓库编写的教学说明，除非文件另有说明，适用 Apache-2.0。
- 维护者原创 Markdown 文档：作者拥有权利且无其他来源限制时适用 Apache-2.0。
- `docs/source-materials/` 及从团队文档提取的图片：保留团队署名。公开展示用于项目复盘和署名，不推定授予统一 Apache-2.0 复用许可。
- 第三方 CCD 工具、驱动、串口助手、SDK 和厂商文件：遵循原始条款，不属于本仓库许可范围。

如文件级声明或权利人的具体条款与本说明不同，以更具体的条款为准。
