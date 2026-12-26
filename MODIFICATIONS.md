# Better Any Ace — 二改记录与来源声明

## 上游基线

- 上游项目：[blitzaceking-ux/AnyACE-PS5](https://github.com/blitzaceking-ux/AnyACE-PS5)，GPL-3.0-or-later。
- 二改基线：上游 `main` 快照（项目版本 `0.9.3-beta`；读取时 GitHub tree SHA 为 `70bb0ef51fb79b4e9641b1ec35b8840cacb36a8b`）。本仓库不是把上游更新自动同步的官方分支。
- 上游作者：Ace（GitHub `blitzaceking-ux`）。AnyACE 是 sinfiltros 的 AnyPad-PS5 的后继二改；更多上游贡献与协议致谢见完整源码包中的原 `README.md` / `CHANGELOG.md`。

## 二改目标与范围

为 AnyACE-PS5 网页“映射”栏增加左右扳机独立的量程校准，并汉化网页。没有改名或替换上游驱动、没有移除上游功能、没有改固件版本号字符串。

## 功能变更

1. `remap_t` 增加 `max_l2`、`max_r2`，默认均为 `255`；它们参与 identity 判断但默认值保持原行为。
2. `trigger_scale(uint8_t v, uint8_t max)`：`max` 为 0 或至少 255 时原样返回；`v >= max` 返回 255；否则返回 `round(v * 255 / max)`（整数实现加 `max/2` 后除以 `max`）。
3. `remap_apply()` 在执行交换/反转/重映射前，先分别缩放物理 L2、R2 的模拟量。按按键映射到 L2/R2 产生的 0/255 保持映射值。
4. 文本配置新增 `l2_max`、`r2_max`；网页 API 查询串新增 `tl`、`tr`。只接受 `1..255` 的十进制整数文本，非法值由网页拦截，不发送保存请求。
5. 持久化沿用每槽按 `vid/pid` 加载保存的 `.remap`，路径 `/data/anypad/remap/VVVV_PPPP.remap`；旧配置缺字段按 255，恢复默认清除校准。
6. 网页界面简体中文化，并在映射弹窗底部加入“扳机量程校准”：左右独立数字输入、实时 `原始值 → 255` 预览、保存与恢复默认提示。
7. 测试页保留当前轮询值；显示来自应用校准后的状态。历史峰值累计到 `>=250` 判定满按；原始最大值需先将对应最大值设回 255 再测。

## 修改文件清单（相对上游基线）

| 文件 | 修改 |
| --- | --- |
| `src/remap.c` | 增加校准函数、字段处理、文本/查询序列化及映射前缩放 |
| `web/index.html` | 简体中文界面、校准控件/验证/回显、测试说明与交互 |
| `src/web_page.c` | 从修改后的 HTML 重新生成的固件内嵌数组；已逐字节验证与 `web/index.html` 相等（58,450 字节） |
| `tests/test_remap.c` | 新增校准往返、默认、边界与非法输入断言 |

还有构建产物 `dist/AnyACE-PS5-0.9.3-beta-calibrated-zh.elf` 与相应校验文件作为本地构建结果生成；发行时以本仓库的 `Better-AnyAce-0.9.3-beta-zh.elf` 命名复制，ELF 字节与构建产物相同。上游原版 ELF 未被覆盖。

## 验证记录

- 开发机主机 C 单元测试：通过（含原有映射与新增校准边界）。
- 真实发布网页 HTML/内联脚本的 JSDOM 交互回归：通过（中文页面、18 项映射、旧配置/坏配置默认值、输入校验、保存/恢复默认、测试页轮询及历史峰值）。
- 使用 PS5 官方 payload SDK 头文件/库与 LLVM/LLD 交叉构建：30 个对象编译、链接成功；最终 ELF 449,496 字节，ELF 结构与动态依赖通过静态检查，内嵌网页比对一致。
- 维护者提供的两张 PS5 实机截图：修改版中文界面已在真实 PS5 运行，新增校准弹窗与左右独立输入可见。截图不证明所有游戏、主机固件、适配器或手柄均达到某种目标端读数。
- 测试与构建为离线/开发机验证加维护者截图；本二改作者没有把未做过的逐游戏端到端测量写成已验证事实。

## 发行 ELF 摘要

```text
文件名: Better-AnyAce-0.9.3-beta-zh.elf
大小:   449496 字节
SHA-256: 5f695a2c5eabfe5930ac7449a299296ffc223eda5b1f7467bf0b36b85c3ecc29
```

重命名不改变 ELF 字节或摘要。`Better-AnyAce-0.9.3-beta-zh.elf.sha256` 中的文件名对应发行命名。

## 许可证与署名

二改源码及二进制继续按 GPL-3.0-or-later 提供；根目录 `LICENSE` 为上游原始许可证正文。Better Any Ace 是非官方二改名称，上游 AnyACE、AnyPad 及其贡献者的署名和权利保留。
