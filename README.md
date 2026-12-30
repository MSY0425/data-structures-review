# 数据结构期末复习 · C++17

[下载离线讲义](https://github.com/MSY0425/data-structures-review/raw/refs/heads/main/数据结构期末复习讲义.html) · [下载全套课件和讲义](https://github.com/MSY0425/data-structures-review/archive/refs/heads/main.zip)

仓库收录 12 份 PDF 课件（共 775 页）和一份交互式 HTML 讲义。讲义按 48 个专题梳理概念、推导、例题和练习，另含两份往年卷、两套模拟卷与两套拓展卷。

## 打开讲义

1. 点击上方「下载离线讲义」。如果进入 GitHub 文件页，请点击 **Download raw file**。也可以在仓库首页选择 **Code → Download ZIP**，解压后打开。
2. 用 Edge、Chrome 或 Firefox 打开 `数据结构期末复习讲义.html`。公式、插图和代码都已嵌入文件，离线即可阅读，无需安装编译器、LaTeX 或启动服务器。
3. 从「目录」选一个专题，先独立完成练习，再展开解析。需要练习手写代码时，打开「手写清单」查看对应课件原页。清单依据本课程要求整理，考试范围以任课老师的说明为准。

计时、自评和进度保存需要启用 JavaScript。笔记、错题和分数保存在当前浏览器中，不会同步到 GitHub。换设备、移动文件或清理浏览器数据前，建议点「工具 → 导出错题与笔记」保存 Markdown 副本。打印时可在「工具」里分别选择题目或解析。

## 运行 C++ 示例（可选）

在讲义里点击「工具 → 导出 C++17 源码」，得到 `ds_review.cpp`。在文件所在目录打开终端，使用支持 C++17 的编译器。示例自带测试入口，无需手动输入数据。

**Windows PowerShell**（安装了 MinGW-w64 的 g++，且已加入 PATH）

```powershell
g++ -std=c++17 -O2 ds_review.cpp -o review.exe
.\review.exe
```

**macOS 或 Linux**（已安装 Clang 或 GCC）

```sh
c++ -std=c++17 -O2 ds_review.cpp -o review
./review
```

如果最后一行显示 `All … checks passed.`，说明内置测试全部通过。若终端找不到编译命令，请先检查编译器是否已安装并加入 PATH。

## 课件索引

| 章节 | PDF |
| --- | --- |
| 1–2 | [绪论](chapter1.0_Introduction.pdf) · [算法分析](chapter2_AlgorithmAnalysis.pdf) |
| 3 | [线性表](chapter3.0_List.pdf) · [栈与队列](chapter3.1_StackQueue.pdf) |
| 4 | [树](chapter4.0_Tree.pdf) · [特殊树](chapter4.1_SpecificTrees.pdf) |
| 5–7 | [散列](chapter5_Hashing.pdf) · [优先队列](chapter6_PriorityQueue.pdf) · [并查集](chapter7_DisjointSet.pdf) |
| 8–9 | [图](chapter8_Graph.pdf) · [排序](chapter9_Sorting.pdf) · [例题](chapter9.1_Examples.pdf) |

## 贡献者

- [MSY0425](https://github.com/MSY0425) 负责资料收集、复习需求与项目维护。
- ChatGPT（OpenAI）协助整理知识点、编写例题与解析、制作交互式讲义。

原课件与往年试题的权利归原作者或相应权利人所有。讲义中的推导和代码可结合原课件核对，欢迎通过 Issues 指出错误。
