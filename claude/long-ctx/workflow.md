
## summary

项目 https://github.com/baarai/artex

82 万行代码

要求 claude 

"深入分析项目架构，memory管理，agent管理，子agent调度，通信，分析结果文档写入 readcode 目录，目录不存在的话创建"

研究 claude 分析大型项目的行为

claude 启动了 如下 agent

- 主 agent
- 4 个 子 agent
  - sub agent 1，分析 artex agent 的调度
  - sub agent 2，分析 artex agent 的 server 架构
  - sub agent 3，分析 artex agent 的 memory 管理
  - sub agent 4，分析 artex agent 间通信
- 辅助 agent
  - 安全审查 agent
  - 报告进度 agent
  - 标题生成 agent

## Agent 身份特征

### 工具配置

- 主 Agent 包含 13 个工具
- 子 Agent 包含 9 个工具

### 请求头

请求头 x-claude-code-agent-id；system 含 cc_is_subagent=true 

```md
x-anthropic-billing-header: cc_version=2.1.358.cbb; cc_entrypoint=cli; cc_is_subagent=true;
```

```json
{
    "headers": {
        "x-claude-code-agent-id": "ab73789e29e14dea1",
    }
}
```

### 安全审查 Agent

没有配置工具，不能调用工具

输出 <block> 裁决结果


## 资源分配

全局 120 轮

- 主 agent: 20 轮
- sub agent1: 21 轮
- sub agent2: 9 轮
- sub agent3: 7 轮
- sub agent4: 8 轮
- 辅助 Agent: 55 轮