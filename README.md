# c-vm-lab

> 用 C 从零手写一台虚拟机，**跟着 Tsoding 的 `bm` / Birtual Machine 系列**走：栈式字节码 VM → 汇编器 → 反汇编器 → 调试器 → 编译到字节码的语言。
>
> **状态：刚立项（2026-12-11）**。参考主线已锁定，实现尚未开工；本文件定「跟谁学 / 造什么 / 怎么组织」，不预先写实现。

---

## 参考主线：Tsoding `bm`（Birtual Machine）

**UP 主**：Tsoding（本名 Alexey Kutepov，GitHub [`tsoding`](https://github.com/tsoding)，早期 ID `rexim`），B 站有中文字幕搬运的硬核 C 直播系列。本仓库跟着他的 `bm` 项目逐节复现 + 做笔记。

> **证据口径**：下表全部来自 2026-12-11 实读 [官方仓库 README](https://github.com/tsoding/bm) 与 [`bm/src/bm.h`](https://github.com/tsoding/bm/blob/master/bm/src/bm.h) 源码逐字核对，**不是二手文章复述**。B 站搬运合集的精确 URL 没定位到，故只给已核实的 GitHub 官方链接，不编造视频链接。

| 维度 | `bm` 的实际做法 | 源码依据 |
|---|---|---|
| VM 类型 | **栈式机**：`Word stack[BM_STACK_CAPACITY]` + `stack_size`，指令 `PUSH / DROP / DUP / SWAP` 配 `PLUSI / MINUSI / MULTI / DIVI / MODI` | `bm.h` 中 `struct Bm` 与 `Inst_Type` |
| 字长 | **64-bit**，`BM_WORD_SIZE 8` + `static_assert(sizeof(Word) == BM_WORD_SIZE)` | `bm.h` |
| 资源上限 | 栈 1024 字 · 程序 1024 条指令 · 内存 **640 KB**（`640 * 1000`，致敬 DOS 640K）· native 1024 | `BM_STACK_CAPACITY` / `BM_PROGRAM_CAPACITY` / `BM_MEMORY_CAPACITY` |
| 指令集 | 约 60 条：有符号/无符号/浮点算术、6 组比较、位运算、8/16/32/64 位读写、I2F/U2F/F2I/F2U 类型转换、跳转/条件跳转/调用/返回、native 宿主调用、`HALT` | `enum Inst_Type`（`INST_NOP` … `NUMBER_OF_INSTS`） |
| 错误模型 | `ERR_STACK_OVERFLOW` / `UNDERFLOW` / `ILLEGAL_INST` / `ILLEGAL_MEMORY_ACCESS` / `DIV_BY_ZERO` / `NULL_NATIVE` 等结构化错误码 | `enum Err` |
| 文件格式 | `.bm`：`BM_FILE_MAGIC 0xa4016d62` · `BM_FILE_VERSION 7` · meta 含 `program_size / entry / memory_size / memory_capacity / externals_size`，`PACK(...)` 保证无 padding | `bm.h` 末尾 |
| 构建 | **`nobuild.c` 自举**：`cc -o nobuild nobuild.c && ./nobuild test`，不依赖 make / cmake | 官方 README Quick Start |
| 五个子项目 | `bm`（VM 定义与模拟器）· `basm`（汇编器）· `debasm`（反汇编器）· `bdb`（调试器）· `bang`（编译到 VM 字节码的过程式语言） | 官方 README Subprojects |

**这套为什么对得上你的主线**：`nobuild` 自举把「编译 / 链接」亲手走一遍；`basm` + `.bm` 文件格式把「符号、重定位、加载」讲透；`bdb` 对应 `03.6` 用户态调试与 GDB 断点单步；64-bit `Word` + 显式内存读写正好接嵌入式 MMIO 与 `volatile` 的心智。

---

## 这个名字怎么来的

| 片段 | 含义 |
|---|---|
| `c` | 实现语言，和「用 C++ / Rust 写 VM」区分开 |
| `vm` | 对象本身（现已锚定 `bm` 的栈式字节码机） |
| `lab` | 交付形态是**逐节可跑实验 + 笔记**，不是要产出生产级 runtime |

为什么不叫 `*-study`：仓库里 `hft-embedded-linux-study`、`game-engine-study` 是「读一本书、按章做笔记」；这里是跟着直播系列从零造一个能跑起来的东西，`lab` 更准确。全小写 kebab-case，遵循仓库「**目录一律英文**」的约定。

备选名（不满意一句话我就改，改名成本为零）：`c-bytecode-vm`、`c-vm-study`、`vm-from-scratch-in-c`、`bm-lab`。

---

## 已锚定 / 仍需你拍板

参考主线锁定后，大半「待定项」有了确定答案：

| 项 | 状态 | 结论 |
|---|---|---|
| VM 类型 | ✅ 已锚定 | **栈式字节码机**（跟 `bm`） |
| 字长 / 内存 / 栈 | ✅ 已锚定 | 64-bit `Word`、栈 1024、程序 1024 条、内存 640 KB |
| 输入形态 | ✅ 已锚定 | 自定义 `.bm` 字节码 + 自带 `basm` 汇编器（不做现成 ISA 二进制） |
| 错误模型 | ✅ 已锚定 | 结构化 `Err` 枚举，不靠 `assert` 一把梭 |
| 构建 | ✅ 已锚定 | 先用 `clang` 单文件编译跑通；`nobuild.c` 自举作为后续一节的专门实验 |
| 远端 | ✅ 已就绪 | `cshonor/c-vm-lab`，`main` 已与 `origin/main` 同步 |
| **复刻程度** | ⏳ 等你一句话 | ① 1:1 跟 `bm` 复现（最省决策） ② 按 `bm` 骨架但自己精简 / 改造 ③ 只看思路、完全自定义 |
| **终点** | ⏳ 等你一句话 | 做到 `bdb` 调试器就停 / 继续做 `bang` 语言 / 再加 JIT |
| **笔记粒度** | ⏳ 等你一句话 | 按 `bm` 五个子项目分章，还是按视频集数一节一篇 |

---

## 建议的第一版路线（按 `bm` 五个子项目重排，**建议、未定**）

1. **`bm` 核心**：`Inst` / `Word` / `struct Bm` 三个结构 + 栈 + `bm_execute_inst` 取指执行；第一版只取 10 条（`NOP / PUSH / DROP / DUP / SWAP / PLUSI / JMP / JMP_IF / CALL / RET / HALT`），跑通「算 1+2+…+10」。
2. **可观测（调试地基）**：`bm_dump_stack`、instruction trace、每步打印 `ip / stack_size`——后面 `bdb` 全靠它。
3. **`.bm` 文件格式**：`Bm_File_Meta` + magic/version + `bm_load_program_from_file`，亲手处理 `PACK` 与字节序（对应 `bm.h` 里 `TODO(#267): bm does not enforce endianess` 这个已知坑）。
4. **`basm` 汇编器**：文本助记符 → 字节码，label / 符号解析，把「编译 / 链接 / 重定位」的心智复用过来。
5. **`debasm` 反汇编器**：从 `.bm` 还原助记符，验证汇编器往返一致。
6. **`bdb` 调试器**：断点、单步、查看栈与内存，接口尽量贴 GDB 习惯。
7. **可选深水区**：`bang` 语言 / native 宿主调用 / 外部 native / JIT / 与 QEMU 对照。

原则是**每一步都有一篇笔记 + 一个能 `cc ... && ./vm` 跑出真实输出的最小实验**，不写空壳章节。

---

## 目录规范（先立规矩，暂不建空目录）

```
c-vm-lab/
├── README.md            ← 本文件：定位 + 参考主线 + 待定项 + 路线
├── .gitignore
├── notes/               ← 逐小节笔记：NN-slug/ 一章一目录，X.Y 一节一篇（对齐 STM32-/hft 规范）
├── labs/                ← 每节配套可跑实验，实验源码与笔记分开
├── src/                 ← VM 实现（bm / basm / debasm / bdb 逐阶段长出来）
├── include/
├── asm/                 ← basm 汇编器与其汇编源码
└── tests/
```

- **目录名一律英文 `NN-kebab-case`**；`.md` 文件名可以是中文（仓库既有惯例）。
- 实验源码改逻辑前先想清楚；笔记里把 C 语法、指针、位运算、`typedef`、函数指针、`packed` 结构体都讲透，不要求读者去翻 `.c`。
- 一篇笔记固定体例：这一节讲什么 → 先用人话说一遍 → 知识点拆开看 → 坑点速查 → 与主线怎么对上 → 衔接 → 代码自测。

---

## 和既有主线的关系

不是另起炉灶，是把前面几条线收拢到一个能动手验证的靶子上：

- **C 语言 / 编译链接 / ELF·DWARF**：`nobuild.c` 自举、`.bm` 文件格式、`basm` 符号解析，等于把「源码 → 目标文件 → 加载执行」亲手走一遍。
- **嵌入式 / MMIO**：显式 `READ8/16/32/64`、`WRITE8/16/32/64` 与 640 KB 扁平内存，和 `GPIOA->ODR` 那套寄存器访问心智直接对上；也能解释「为什么要 `volatile`」。
- **调试（03.6 / GDB）**：自己写的 VM 加断点/单步最直观，`-g3`、栈回溯、core dump 这些概念可以拿最小实现复刻。
- **HFT**：解释器分派开销、分支预测、缓存局部性，天然是低延迟话题的缩小版实验台。

---

## 工具链与验收（沿用本机既有环境）

- 编译：`clang` + `ld.lld`（不引入 GNU 交叉工具链）；本机 micromamba `cdev` 环境可用，Pi 侧 gcc14.2 / clang19 备用。官方 `bm` 用 `cc` + `nobuild.c`，两边不冲突。
- 每篇笔记的「代码自测」必须给：编译命令、真实运行输出、预期现象、翻车点；没实跑的明确标注「未实跑」，不冒充实测。
- 提交纪律：一个批次一次 `commit + push`；实验源码与笔记分开改，`git diff --check` 干净再提交。

---

## 当前进度

- [x] 立项、命名、目录规范
- [x] 建 GitHub 远端：[cshonor/c-vm-lab](https://github.com/cshonor/c-vm-lab) · `git@github.com:cshonor/c-vm-lab.git`；`main` 已与 `origin/main` 同步（本机未装 `gh`，走 SSH remote + `git push -u`，无需 token）
- [x] 锁定参考主线：Tsoding [`tsoding/bm`](https://github.com/tsoding/bm)，架构已按 `bm.h` 源码逐字核实
- [ ] 拍板复刻程度 / 终点 / 笔记粒度（上面三行 ⏳）
- [ ] 最小可跑闭环（lab 01 + 对应笔记）
