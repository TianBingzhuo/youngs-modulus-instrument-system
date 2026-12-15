# From 3,648 bytes to one measurement

[中文导读](#中文导读) · [Acquisition](#acquisition) · [Detection](#dark-region-detection) · [Fit](#least-squares-calculation) · [Files](#persistence-and-file-operations)

This walkthrough maps the maintained WinUI code to its actual calls. Follow [ExperimentPage.xaml.cs](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs) and the [matching UI](../app/YoungsModuleTest/Views/ExperimentPage.xaml) side by side. The pseudocode omits styling and routine exception text.

| Layer | What the evidence supports |
|---|---|
| 2025 competition | The team documents describe the instrument and planned functions. They do not freeze the exact contest binary or code. |
| First publication and pre-maintenance | `a3abf30` was the first public snapshot. `3a8a006` preserved the earlier 3,648-byte extraction, low-valley rule, 0.530 m fit length and TXT writer. |
| Maintained implementation | The source at `64a4f33` is unchanged in `a1f7681`. It adds bounded buffering, lifecycle and file checks, and uses the configured wire length. [Maintenance notes](maintenance.md) describe the changes. |
| Later examples | The [Python line generator](../simulations/simulated_ccd_reader.py) uses synthetic bytes. The [console tests](../tests/Maintenance.Tests/Program.cs) link three C# helpers. Neither runs a WinUI acquisition session. |

A frame, a plot and a saved row have different lifetimes. The receiver queues bytes. Polling takes a frame. The UI may drop it. A click on Record samples the last displayed data, which can be old or imported.

## Navigation and Page Lifetime

[Main window](../app/YoungsModuleTest/MainWindow.xaml.cs#L29-L107) · [Home](../app/YoungsModuleTest/Views/HomePage.xaml.cs#L98-L218) · [Experiment entry](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L81-L183)

```text
launch -> navigate Home
open saved experiment -> navigate with record, then select Experiment in sidebar
sidebar selection -> navigate only if target type differs from current type

construct experiment page -> initialize controls and load app-level wire settings
enter -> mark active, apply software lock, optionally load record
      -> enumerate cameras, then ports, queue UI list updates
leave -> mark inactive, await port cleanup, await camera cleanup
close window -> defer first close, disable navigation and lock button
             -> if current page is Experiment, await its shutdown
             -> allow close in finally
```

Navigation away starts asynchronous cleanup. It does not wait for a record save to finish. Selecting the first camera during enumeration does not start its preview. [Camera initialization, capture and cleanup](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L233-L390) share their own gate. A change of camera stops an active preview.

## Software Stop

| Action | Actual effect |
|---|---|
| Stop CCD | Set collecting false, increment generation, cancel and await polling, dispose the token source and clear the in-memory FIFO. The connection and last displayed data remain. |
| Title-bar lock | Set the window-wide lock. Block new starts, integration changes, recording and CSV imports. Apply the stop sequence on the experiment page. Camera, exports and row deletion have separate controls. |
| Unlock | Recompute enabled controls. Start again explicitly. An input fault still requires a successful connection. |
| Disconnect for cleanup | Mark disconnected, stop polling, detach the callback, clear the FIFO, then dispose the port outside the port lock. |

The hardware hooks `StopAllOperations` and `ResetInstrument` are empty. Neither software stop sends a hardware shutdown command. An in-flight write can finish or time out. A record save already in progress is not cancelled by the software lock.

## Acquisition

[Connection and receive](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L489-L643) · [Start, stop and poll](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L660-L756) · [FIFO](../app/YoungsModuleTest/Maintenance/CcdFrameBuffer.cs)

```text
select a port under the connection gate:
  clean up the previous port
  if active, open at 921600 baud, 8N1, read/write timeouts 1000 ms
  if still active, install port and receive handler, reset input fault
  dispose any uninstalled handle

change integration -> remember the selected hex tag for the next Start
Start under the collection gate:
  require active, unlocked, fault-free, connected and idle
  under the port lock, check open handle, discard serial input, clear FIFO
  set collecting, create cancellation source, increment generation
  launch and retain the task with this generation and integration byte

polling task:
  write integration byte once (default 0xB1, labeled 10 µs)
  repeat until cancellation or error:
    write 0xA2
    await 100 ms with cancellation
    try to consume ONE buffered frame
    await 200 ms with cancellation

DataReceived under the port lock:
  ignore a different sender, idle run or existing input fault
  remember generation
  read available count, reject > 14592, return on zero
  read once and append only the actual number of bytes returned
  if append exceeds remaining capacity, FIFO clears and reports failure
  on exception or failure, set input fault, cancel token, post fault
```

The two waits are scheduling delays. They imply neither a fixed frame rate nor a response deadline. The 1,000 ms serial timeout does not make a silent device fault after one second. Partial input can remain queued across polls.

The FIFO holds up to four frames. An oversized pending read is rejected before reading. A cumulative overflow is detected inside `Append`. Both lead to the receive-fault path. A polling exception instead posts a fault if cancellation was not requested. The posted handler takes the connection gate, ignores stale generations, then sets the fault, cleans up the port and requests reconnection. Fault dispatch uses `TryEnqueue` without checking its return value. UI delivery and cleanup through this path therefore depend on a working dispatcher.

## Frame Dispatch

```text
TakeFrame under the FIFO lock:
  if fewer than 3648 bytes, return null without consuming anything
  otherwise remove exactly 3648 bytes in arrival order
if null, return
if another display callback is pending, drop this already-consumed frame
otherwise reserve the display slot and attempt to enqueue:
  accept only if active, unlocked, collecting and generation still matches
  replace displayed data with (index, raw byte) pairs
  detect boundaries, plot, update statistics
  release slot in finally
if enqueue failed, release slot without restoring the frame
```

For example, 1,000 bytes followed by 2,648 bytes produce one frame. A single 7,296-byte append can supply two successive takes. The application calls this helper only once per polling cycle. Additional bytes stay queued until a later take, a clear or a fault. A pending UI update can cost an entire frame. There is no per-request identifier, frame marker, checksum check or automatic recovery of alignment. Generation numbers belong to software tasks, not incoming bytes.

## Dark-Region Detection

[The detector](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L759-L853) searches for a low-intensity region. Names such as `IlluminatedLength` are historical and refer here to the detected dark-region width.

```text
N = number of intensity samples

for i in 0..N-1:
  smoothed[i] = mean(intensity[max(0, i-5)..min(N-1, i+5)])
  # inclusive endpoints: up to 11 samples

firstAverage = mean(smoothed)
belowAverage = values in smoothed that are <= firstAverage
secondAverage = mean(belowAverage)
threshold = secondAverage + 5

low = indices whose smoothed value <= threshold

if low has at least 4 indices:
  left, right = low[1], low[-2]
else if low has 2 or 3 indices:
  left, right = low[0], low[-1]
else:
  minimum = first index with the minimum smoothed value
  left = max(0, minimum - 100)
  right = min(N - 1, minimum + 100)

if left >= right:
  center = floor(N / 2)
  left = max(0, center - 50)
  right = min(N - 1, center + 50)

widthPixels = abs(right - left)
widthMm = widthPixels * 8.0 / 1000
```

`SmoothData(intensities, 10)` does **not** mean a ten-sample window: the original inclusive loop uses up to eleven samples. The offset is **+5**, despite an old comment that said +10.

This rule can span disconnected low regions and returns a wide region even for a flat frame. Those behaviors are retained so the algorithm remains traceable. The maintained recording handler rejects frames without any intensity variation; it does not certify other frames as optically valid.

The helper methods for continuous regions and boundary extension are outside this call path. The displayed curve joins raw samples. The chart labels extend to 3,648 even though the last valid sample index is 3,647.

| Input | Boundaries | Separation | Optical width | Record condition |
|---|---|---|---|---|
| [Synthetic dark band](../simulations/simulated_ccd_reader.py) with raw indices 1400 through 2200 at 40 and all others at 200 | 1406 to 2194 | 788 | 6.304 mm | Has contrast. Other guards still apply. |
| All 3,648 samples zero | 1 to 3646 | 3,645 | 29.160 mm | Rejected as flat despite the nonzero width. |

## Statistics and Measurement Records

[Statistics and recording](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1133-L1304) · [Deletion](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1306-L1340)

```text
display raw maximum, minimum and mean
calculate the raw mean over left..right, including both endpoints
contrastPercent = 0 if max + min == 0
                  else 100.0 * (max - min) / (max + min)

Record:
  require active, unlocked, fault-free and no other row save in progress
  require finite nonnegative load in kg and finite positive optical width
  require exactly 3648 samples and raw maximum != raw minimum
  mark saving, append measurement to memory, refresh list
  first row with no active record -> create record with null modulus and save
  existing record -> serialize all rows, recompute fit, save finite GPa or null
  call CalculateYoungsModulus and set row status
  on exception, keep rows in memory and show warning
  release saving flag in finally

Delete one row or clear rows:
  skip while saving, otherwise remove in memory, renumber and refresh
  recalculate, then update active experiment if present
  on failure, warn without undoing the in-memory edit
```

Record does not require a running or connected CCD. Stop and Start clear buffered bytes but leave the displayed frame intact until replaced. The same frame can be recorded twice, including after CSV import. A row captures click time, material, load, boundary indices, separation and optical width. `ActualLength` duplicates that width. No row stores the frame source, acquisition time or a calibration snapshot. Clearing the list leaves an existing experiment with zero rows. Deleting an entire experiment uses a separate confirmed action on Home.

## Least-Squares Calculation

```text
N = number of rows before filtering
require N >= 2
retained = all rows
if N >= 4:
  lengths = sorted optical widths
  Q1 = lengths[floor(N / 4)]
  Q3 = lengths[floor(3 * N / 4)]
  IQR = Q3 - Q1
  retained = rows with widths in [Q1 - 1.5 * IQR, Q3 + 1.5 * IQR]

n = number of retained rows
require n >= 2
sort retained measurements by load
baseWidth, baseLoad = first measurement

for each retained point:
  x = (widthMm - baseWidth) * ccdToWireRatio / 1000   # metres
  y = (loadKg - baseLoad) * 9.8                      # newtons

D = n * sum(x*x) - sum(x)^2
if abs(D) < 1e-10: return no result
slope = (n * sum(x*y) - sum(x)*sum(y)) / D

wireLengthM = configuredWireLengthMm / 1000
wireDiameterM = configuredWireDiameterMm / 1000
area = pi * (wireDiameterM / 2)^2
return abs(slope * wireLengthM / area / 1e9)         # GPa
```

[The fit](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1387-L1475) uses zero-based quartile indices and an intercept. The row count in the regression is taken **after filtering**. Filtering can also update the status text and is repeated for correlation. It leaves the displayed list and the serialized measurement rows intact. The absolute value can hide an unexpected slope direction. Two rows alone do not guarantee a usable fit.

The active fields are `_wireLength`, `_wireDiameter` and `_ccdToWireRatio`. [Defaults and local settings](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1846-L2045) give 530 mm, 0.5 mm and 0.343 before any valid overrides. The unused `SetExperimentParameters` writes different fields. Changing app settings triggers calculation but does not by itself rewrite the saved experiment. Local settings write failures go to debug output.

[The correlation routine](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1491-L1517) filters again and squares Pearson's r for width differences and loads multiplied by 9.8. It returns zero for too few points or an absolute correlation denominator below `1e-10`. It supplies no uncertainty estimate. The result text assignments are commented out, and the [two panels](../app/YoungsModuleTest/Views/ExperimentPage.xaml#L201-L226) are collapsed. A finite modulus stored by `UpdateExperimentRecord` need not appear in the interface or TXT.

## Persistence and File Operations

[File helper](../app/YoungsModuleTest/Maintenance/RecordFile.cs) · [Record schema](../app/YoungsModuleTest/Views/HomePage.xaml.cs#L242-L307) · [Restore](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1678-L1765)

```text
save or delete under the shared process-local gate:
  read experiment_records.json as strict UTF-8, maximum 32 MiB
  missing file -> empty list
  otherwise deserialize an array and reject null records
  save -> replace first matching name, or append
  Home delete -> remove all matching names, or clear all if requested
  serialize the whole array, check byte limit
  write a new same-directory temporary file and flush to disk
  move over destination, attempt temporary-file cleanup in finally
  refresh Home after successful Home deletion

open a record from Home:
  decode optional measurementData and ccdData JSON strings
  require at most 10000 rows, finite nonnegative loads and finite positive widths
  require empty frame or exactly 3648 ordered byte samples
  try decoding the first 16 photo entries, skipping invalid ones
  apply to active page and recompute boundaries if a frame exists
  restore integration selection on label match and attempt fit
```

The legacy image reader skips empty strings, Base64 strings longer than 4,194,304 characters, images larger than 16,000,000 pixels and entries that fail decoding.

The 10,000-row limit is a **load check**. The append handler has no matching count guard. A file can pass the outer array check and fail when a nested measurement list opens. The gate does not synchronize other processes. Opening a record does not restore its wire parameters or reopen its camera and port.

### CSV and TXT

[Pickers and writers](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1521-L1676) · [CSV parser](../app/YoungsModuleTest/Maintenance/CcdCsv.cs)

| UI label | Operation and limits |
|---|---|
| 导入历史数据 | Read a single CSV. Require active, unlocked, idle and fault-free both before and after reading. Reject invalid UTF-8 or more than 128 KiB. Accept `pixelIndex,intensity` or `像素索引,光强度`, optional UTF-8 BOM, then 3,648 contiguous rows indexed 0 through 3647 with integer values 0 through 255. Trailing blank lines are allowed. Replace the frame, analyze and redraw. Measurement rows remain unchanged. |
| 导出CCD数据 | After file selection, write `像素索引,光强度` and all current raw index/value pairs. No minimum row count. An empty frame exports only the header and fails the import check. No plotted image is written. |
| 保存实验报告 | Copy current material, integration label, hidden result strings, measurement rows, displayed statistics, point count and status. Rows use one decimal place for kg and three for mm. Current statistics can describe a different frame from the last record. The writer copies `-- GPa` and `--` from the hidden controls. It does not run the fit or read the stored modulus. |

## Unfinished Snapshot Code

[The unused snapshot path](../app/YoungsModuleTest/Views/ExperimentPage.xaml.cs#L1777-L1844) includes CCD data, photos and device settings. Ordinary measurement saves do not call it. The bitmap-to-Base64 method returns an empty string. Separate JPEGs in the Pictures library survive the page's 16-thumbnail limit.

## Suggested checks

These are proposals for future UI verification, separate from the existing helper tests.

- Stop after frame A, start again and check what Record sees before frame B arrives.
- Import a synthetic trace, change the integration selection and compare the report with the row and CSV. Keep the synthetic dataset separate from real experiments.
- Compare a four-row fit with one containing a width outlier. Check the retained count, saved rows and hidden labels separately.
- Exercise both sides of the 10,000-row restore boundary in a disposable dataset.

## 中文导读

- **版本。** 2025 年团队资料用于了解方案。`3a8a006` 是维护前的公开快照，`64a4f33` 为此处对应的维护版源码。未核定比赛现场运行文件与公开快照逐字节相同。
- **采集。** 先发一次积分时间指令，循环发 `0xA2`，等待 100 ms，最多取一帧，再等待 200 ms。每次读取的实际字节数才进入队列。3,648 字节拼成一帧，容量 14,592 字节。界面更新繁忙时，已取出的帧可以丢弃。软件代次只区分任务，无法给串口字节补上帧头。
- **分析。** 最多 11 点滑动平均，二次均值加 5 为阈值。取所有低于或等于阈值的位置，按数量选择边界。宽度由下标差乘 0.008 mm 得出。全黑帧也可能算出宽度，但记录时会拒绝。
- **记录与计算。** 点击记录使用当时显示的帧，可能来自上一轮或离线导入。拟合先按光学宽度筛选，再用保留行数、最小载荷基准和当前钢丝参数估算模量。保存时可写入有限结果，页面与 TXT 中仍可能只有占位文字。
- **文件。** “导入历史数据”只换单帧。“导出CCD数据”写原始像素。“保存实验报告”复制测量列表与当前界面文本。首页用 JSON 维护实验列表，JPEG 单独保存。旧记录的参数需自行核对。详见[操作说明](software-operation-guide.md)。
