
记录了一些 codex 非常傻的行为

## number 1

与 claude 相比，10 倍 token 消耗

![tokens](assets/tokens.png)


## number 2

我让它写一个单元测试，待测函数是 private ，为了保持函数私有性，它居然复制了一份函数到测试用例中

没办法，把 DRY 规则写入 AGENT.md

![DRY](assets/DRY.png)


搜索 '批评'

[session](./assets/rollout-2026-12-27T14-33-19-01a2b634-21b9-7860-9fd0-789b5393137a.jsonl)


## number 3

UI 测试代码不容易写，常规做法是把业务逻辑独立出来，用监听方式更新 ui 状态

codex 确实把业务逻辑独立了出来，但没有跟 ui 代码挂钩, 测了个寂寞

![ui_testcase](assets/ui_testcase.png)
