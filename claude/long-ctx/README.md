## claude

2.1.358 (Claude Code)

探索 claude 长上下文管理能力

---

## tools


![tools](assets/tools.png)

sub agent tools

![tools_subagent](assets/tools_subagent.png)


---

## prompts

- [1.md](./prompts/1.md)
- [2.md](./prompts/2.md)
- 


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

产生 1 篇文档

```sh
-rw-r--r--@ 1 staff    30K  1月  1 21:44 architecture-analysis.md
```

消耗

![token](./assets/tokens.png)