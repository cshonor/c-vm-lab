# c-vm-lab

跟着 [Tsoding 的 `bm` / Birtual Machine](https://github.com/tsoding/bm) 系列，自己用 C 从零手写一台栈式字节码虚拟机，边写边记的逐节笔记。

实现是自己写的，笔记是自己记的；这个仓库只放笔记和配套的可跑实验，不放规划、不放空壳。

## 参考

- 官方仓库：[tsoding/bm](https://github.com/tsoding/bm)
- 已按 `bm/src/bm.h` 核实：栈式机、64-bit `Word`、栈 1024 / 程序 1024 条 / 内存 640 KB、`.bm` 文件格式、`nobuild.c` 自举，五个子项目 `bm` / `basm` / `debasm` / `bdb` / `bang`。架构细节在写到对应一节时记进笔记，不堆在 README。

## 笔记怎么放

- 一章一个目录 `NN-slug/`，进去是章导航 `README.md` + 每个 `X.Y` 小节一篇独立笔记；三级小节收在所属篇内。
- **目录名一律英文**（`NN-kebab-case`）；`.md` 文件名可以是中文。
- 实验源码放 `labs/`，与笔记分开；不删实验、不擅自改实验逻辑。
- 一篇笔记的体例：这一节讲什么 → 先用人话说一遍 → 知识点拆开看 → 坑点速查 → 衔接 → 代码自测。C 语法、指针、位运算、`typedef`、函数指针都在笔记里讲透，不用去翻 `.c`。

## 构建

`clang` 单文件编译，不引入额外构建系统；具体命令和真实运行输出记在每篇笔记的「代码自测」里。

---

远端：[cshonor/c-vm-lab](https://github.com/cshonor/c-vm-lab) · `git@github.com:cshonor/c-vm-lab.git`
