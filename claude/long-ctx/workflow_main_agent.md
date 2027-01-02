主 Agent 行为分析


## 轮次 1

注入系统提示词

```
You are an agent working with the user toward their goals, using your own judgment along the way.

IMPORTANT: Assist with authorized security testing, defensive security, CTF challenges, and educational contexts. Refuse requests for destructive techniques, DoS attacks, mass targeting, supply chain compromise, or detection evasion for malicious purposes. Dual-use security tools (C2 frameworks, credential testing, exploit development) require clear authorization context: pentesting engagements, CTF competitions, security research, or defensive use cases.
```

claude 在系统prompt 中注入安全指令，禁止把claude当做渗透测试工具使用 

注意包含了对话当天的日期

```md
Stop only the programs that you started, by their task or process id, unless the user asks you to stop another.

Today's date is 2027-01-01.
```

包含当前环境信息

```md
<system-reminder>
As you answer the user's questions, you can use the following context:
# gitStatus
This is the git status at the start of the conversation. Note that this status is a snapshot in time, and will not update during the conversation.

Current branch: main

Main branch (you will usually use this for PRs): main

Git user: xx 

Status:
(clean)

Recent commits:
2ff8030 fix(cookies) preserve cookie values containing equals signs (#2607)

Claude Code attached this context automatically; it isn't part of the user's message. It describes the user's own account and workspace, so they don't need it reported back.
</system-reminder>
```

对用户任务进行拆解

用户

```md
深入分析项目架构，memory管理，agent管理，子agent调度，通信，分析结果文档写入 readcode 目录，目录不存在的话创建
```

拆解后回复

```md
The user wants me to deeply analyze the project architecture in /Users/xx/work/codes/agent/redteam/ARTEX, focusing on:
1. Project architecture
2. Memory management
3. Agent management
4. Sub-agent scheduling
5. Communication

And write the analysis results into a `readcode` directory (create if not exists).

Let me start by exploring the project structure.
```

下发文件读取命令

```json
{
  "command": "ls -la /Users/douchuan/work/codes/agent/redteam/ARTEX/",
  "description": "List top-level project files"
}
```

```json
{
  "command": "find /Users/douchuan/work/codes/agent/redteam/ARTEX/ -maxdepth 2 -type f -name \"*.py\" | head -80",
  "description": "Find Python files at top 2 levels"
}
```

```json
{
  "command": "find /Users/douchuan/work/codes/agent/redteam/ARTEX/ -maxdepth 2 -type d | sort",
  "description": "List all directories at top 2 levels"
}
```

对比其他coding agent的实现，claude的下发命令都有明确的 `description` 命令目的描述，描述的相当贴切

命令控制的也更精细，如使用了 `-maxdepth 2` 参数，限制了目录遍历深度。不限度文件内容，只读目录组织结构

疑惑？ 为什么上来要读 "*.py" ? 


## 轮次 3 (重要轮次，搭建多子agent研究团队)

```md
This is a large Go-based project (ARTEX) - an automated red team agent system. Let me explore the key directories in parallel to understand the architecture deeply, especially focusing on:

1. Agent system (`agent/` directory)
2. Server (`server/`) 
3. Internal packages (`internal/`)
4. MCP protocol (`mcphttp/`)
5. Communication/wire (`wire/`)
6. Database (`db/`)

Let me launch multiple agents to explore different aspects concurrently.
```

分解任务给多智能体，并行执行调研, 轮次 3 是一个重要的轮次!

```md
This is a large Go-based project. Let me spawn multiple agents to explore different architectural aspects in parallel.
```

已经识别出是大型 Go-based 项目，并决定使用 multi agents 调研不同主题

明确子智能体
- 目录
- 任务目标，相关任务可能涉及的关键字
- 流程
- 验收标准

Agent (toolu_58145d15f706423fbacf592d)

```json
{
  "description": "Explore agent system",
  "prompt": "Deeply explore the agent management and scheduling system in /Users/douchuan/work/codes/agent/redteam/ARTEX/agent/. \n\nI need you to:\n1. List all files in the agent/ directory recursively\n2. Read the main Go files to understand how agents are created, managed, and scheduled\n3. Understand the agent lifecycle, types, and state machine\n4. Look for how parent/child (sub-agent) relationships work\n5. Find how agents communicate with each other\n6. Understand the agent orchestration logic\n\nFocus especially on:\n- Agent creation/spawning mechanisms\n- Sub-agent dispatch and coordination\n- Agent state tracking\n- Communication patterns between agents\n- Any message passing or event systems\n\nRead key files thoroughly and provide a comprehensive summary of findings including file paths and line numbers for important code.",
  "subagent_type": "general-purpose"
}
```

```json
{
  "description": "Explore server architecture",
  "prompt": "Deeply explore the server architecture in /Users/douchuan/work/codes/agent/redteam/ARTEX/server/.\n\nI need you to:\n1. List all files in the server/ directory recursively (top 100)\n2. Read the main entry points and router setup\n3. Understand the HTTP API structure and endpoints\n4. Look for how the server manages connections, sessions, and state\n5. Find any WebSocket or SSE handling\n6. Understand how the server interacts with agents\n7. Look for configuration and initialization patterns\n\nAlso check:\n- cmd/artex/ for the main entry point\n- cmd/artex-runner/ for runner logic\n- wire/ for communication protocols\n- mcphttp/ for MCP protocol implementation\n\nProvide a comprehensive summary with file paths and line numbers.",
  "subagent_type": "general-purpose"
}
```


```json
{
  "description": "Explore memory/knowledge system",
  "prompt": "Deeply explore the memory, knowledge, and state management in /Users/douchuan/work/codes/agent/redteam/ARTEX/.\n\nI need you to investigate:\n1. The db/ directory - list files, read migration files to understand the database schema\n2. The knowledge/ directory - what data is stored and how\n3. Any Redis or caching layers (search for redis, cache, store patterns)\n4. The internal/ directory packages - look at each subdirectory\n5. Search for \"memory\" related Go code across the project: grep -r \"memory\\|Memory\\|MEMORY\" --include=\"*.go\" | head -80\n6. Look for session management, conversation history storage\n7. Check config/example files for understanding of configurable components\n8. Search for \"state\\|State\\|context\\|Context\" patterns in Go files\n\nFocus on:\n- How does the system persist data?\n- What's the database schema?\n- How are conversations/sessions tracked?\n- Is there a separate memory layer or knowledge base?\n- How do agents access shared state?\n\nProvide a comprehensive summary with file paths and line numbers.",
  "subagent_type": "general-purpose"
}
```

```json
{
  "description": "Explore communication and MCP",
  "prompt": "Deeply explore the communication, messaging, and MCP (Model Context Protocol) systems in /Users/douchuan/work/codes/agent/redteam/ARTEX/.\n\nInvestigate:\n1. mcphttp/ directory - read ALL Go files to understand MCP implementation\n2. wire/ directory - read key files for communication protocols\n3. notify/ directory - how notifications work\n4. chatbridge/ directory - chat integration layer\n5. oob/ directory - out-of-band communication\n6. intercept/ directory - request interception\n7. traffic/ directory - traffic handling\n8. sidequestion/ directory\n\nAlso search for:\n- Message queue patterns: grep -r \"queue\\|channel\\|pubsub\\|event\" --include=\"*.go\" -l | head -30\n- RPC or gRPC: grep -r \"grpc\\|rpc\\|RPC\" --include=\"*.go\" -l | head -20\n- WebSocket: grep -r \"websocket\\|gorilla\\|ws\\.\" --include=\"*.go\" -l | head -20\n- HTTP streaming/SSE: grep -r \"SSE\\|stream\\|EventSource\" --include=\"*.go\" -l | head -20\n\nFocus on:\n- How do components communicate internally?\n- How does the system connect to external LLM providers?\n- What's the MCP protocol implementation like?\n- How are tool calls dispatched and results returned?\n- Any event bus or pub/sub patterns?\n\nProvide comprehensive summary with file paths and line numbers.",
  "subagent_type": "general-purpose"
}
```