
所有 coding agent 总结起来，就是

```py
loop:

  coding agent 提供一组 tools & skill
  
  llm 基于 coding agent 送过来的上下文思考, 下一步需要调用哪个工具

  coding agent 收到 llm 的 response

  if 需要调用工具:
    coding agent 执行工具调用，并把工具产生的结果反馈给 llm
  else:
    llm 判断已经达成目标，退出循环
```

各 coding agent 差异主要体现在

- prompts 不同，行为可能会大不相同
- 提供的 tools 数量和功能不同
- 上下文管理能力
- 安全围栏 

从 coding agent 项目也可以看出来，agent 项目与传统软件项目的区别，决策已经由 llm 来负责了。

而软件只负责执行工具，整理上下文，post messages