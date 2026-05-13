AI-Driven Web3 API Automation & Audit Platform
这是一个基于多智能体协作（Multi-Agent Collaboration）的 Web3 接口自动化测试与安全审计平台。本项目利用 Gemini 与 Claude Code 的长链推理能力，解决了链上信息碎片化及自动化测试脚本编写门槛高的核心痛点。

🚀 核心特性
多 Agent 协同体系：集成 Planner、Coder 和 Executor 三类智能体，实现从自然语言需求到测试执行的全自动化闭环。

Web3 原生支持：深度集成 solana/web3.js，支持对 Phantom 钱包交互及 SOL 转账接口的实时监控与模拟测试。

极致效率提升：通过 AI 驱动的自动化流，将单次资产风险研判与接口测试耗时从 30 分钟大幅缩减至 2 分钟以内。

安全审计建模：实时分析智能合约逻辑，自动识别潜在的权限漏洞或 Rug Pull 风险。

🛠️ 技术栈
LLM 推理层：Gemini 1.5 Pro / Claude 3.5 Sonnet。

前端展示：React + Tailwind CSS (包含实时 Agent 协作日志动画)。

链上交互：Solana Web3 SDK。

📦 逻辑流展示 (Workflow)
需求解析 (Planner)：Agent 接收用户指令（如“测试 SOL 跨境转账接口稳定性”）并生成执行路径。

代码重构 (Coder)：AI 自动编写符合 Web3 规范的签名逻辑与测试用例。

闭环验证 (Executor)：自动运行单元测试并进行数据一致性校验。

📈 实践成果
本项目已在个人 Web3 学习与实践中落地：

测试覆盖率：API 自动化覆盖率提升至 95% 以上。

安全性：成功识别多次链上异常操作，有效保障了个人数字资产安全。
