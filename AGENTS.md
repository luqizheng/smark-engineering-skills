# AGENTS.md — Engineering Skills 硬规则

1. **本仓库提供给成熟外部 AI Agent 工具使用的可复用 Skills，不开发或承载 Agent Runtime。**
   Skills 面向 Codex、Trae、Claude Code、DSH、OpenCode 等外部工具。不得在本仓库构建替代型编码 Agent、架构设计 Agent、Agent Harness、Runner、MCP Task Scheduler 或项目管理平台。

2. **Skills 是工作方法与专业指令，不是任务权威或执行平台。**
   Skill 可以指导外部 Agent 如何开展编码、架构设计、技术领域调查/比较/讨论、测试、审查和文档工作；但任务目标、范围、约束、验收条件和交付要求由调用方（例如 AI-PM）提供。Skill 不得擅自创建/批准业务 Task、改变项目权威知识或绕过人类审批。

3. **保持 Agent 工具中立。**
   可提供不同工具的安装/调用适配说明，但可复用 Skill 的核心内容不得依赖某一家工具的私有 Agent 组织或会话协议；不得假设 AI-PM 内部运行了这些 Skills 或拥有自己的专业执行 Agent。

4. **成果与权威分离。**
   Skill 指导产生的报告、代码、设计、研究结论和证据均是待提交成果。是否接受、如何归档到附件、KB、Product Cognition、Project Cognition、Requirements、Design/ADR 等，由对应业务平台依其治理流程决定；Skill 不赋予成果正式权威性。
