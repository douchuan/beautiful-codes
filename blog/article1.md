
所有 coding agent 总结起来，就是

```
loop:

  coding agent 提供一组 tools & skill
  
  llm 思考, 编排工具调用
  
  coding agent 调用工具，获取结果并反馈给 llm

  if 实现目标:
    break
```

各 coding agent 差异主要体现在

- prompts 不同，行为可能会大不相同
- 提供的 tools 数量和功能不同
- 上下文管理能力
- 安全围栏 
