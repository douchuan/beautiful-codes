## pi

pi --version
1.12.0

探索 pi 的长上下文管理能力

---

## tools

![tools](assets/tools.png)

---

## prompts

- [1.md](prompts/1.md)

---

## 大型项目架构分析

https://github.com/baarai/artex


```bash
    3064 text files.
    3041 unique files.
      40 files ignored.

github.com/AlDanial/cloc v 2.12  T=18.46 s (164.7 files/s, 54988.2 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Go                            2250          44455          71927         667324
TypeScript                     303           4653           3346          73653
JSON                            38              4              0          62119
Markdown                       124           5777              4          20013
JavaScript                     114           1761            848          19412
Python                          53           2107            966          16163
Bourne Shell                    33            538            972           6051
YAML                            32             79            880           3594
Text                            12            121              0           3311
SQL                             62            148            784           2236
Dockerfile                       7             25            226            578
CSS                              5             35             26            573
HTML                             2             33             16            313
XML                              1              0              0             34
TOML                             1              7              4             25
DOS Batch                        1              6             12             24
SVG                              3              0              0              3
-------------------------------------------------------------------------------
SUM:                          3041          59749          80011         875426
-------------------------------------------------------------------------------
```

设置多目标提示词:

```
深入分析项目架构，memory 管理，agent 管理，子 agent 调度，通信，分析结果文档写入 readcode 目录，目录不存在的话创建
```

产生 6 篇文档

```sh
-rw-r--r--@ 1 staff    19K 12月 31 09:14 agent-management.md
-rw-r--r--@ 1 staff    27K 12月 31 09:11 architecture-analysis.md
-rw-r--r--@ 1 staff    11K 12月 31 09:17 communication-patterns.md
-rw-r--r--@ 1 staff    11K 12月 31 09:12 memory-management.md
-rw-r--r--@ 1 staff   3.8K 12月 31 09:17 README.md
-rw-r--r--@ 1 staff    16K 12月 31 09:16 sub-agent-scheduling.md
```

消耗

![tokens](assets/tokens.png)


## 结论

[workflow](./workflow.md)

把 trace 梳理一遍，发现其投入和产出严重对不上，实际 87 万行代码的项目，仅读了几百行代码和一些目录，就交付出了架构分析文档:

- 支撑这 6 份文档的源码是 8 个文件加 1 个测试文件；实际，光 `agent/` 一个目录，就有 163 个非测试 Go 文件
- `engine.go` 被请求读了 6 次，累计 1600 行 (源文件有 3031 行)，真正给到 llm 上下文的只有约 700 行，反复读前 400 行
- 主文档 architecture-analysis.md 从零写了 3 次

该 coding agent 很快摸对项目的骨架。但"摸对骨架"和"读懂实现"之间有很大距离：

- 抽样覆盖度
- 工作账本
- 验证闭环

这些约束，37 个轮次都没有，在消耗了 180 万 token 之后，产生了一堆毫无价值的文档。

问题来了：

对于大型代码库理解、架构分析、安全审计这样的开放性任务，Agent 的结论是否建立在充分、可追溯、可验证的证据之上？

研究文章:

- [Coding Agent 的结论可信吗？大型代码库审计的证据困境](./blogs/article.md)
