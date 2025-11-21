# OpenManus 学习指南 / Learning Guide

## 中文说明

### 📚 文档概览

为了帮助你深入理解 OpenManus 项目并在面试中出色表现，我创建了以下文档：

1. **OpenManus项目深度解析.md** (42KB, 1478行)
   - 最全面的中文技术文档
   - 涵盖从基础到高级的所有内容
   - 包含面试常见问题解答

2. **OpenManus-Project-Deep-Dive.md** (29KB, 959行)
   - 完整的英文技术文档
   - 适合国际化场景使用
   - 内容与中文版对应

3. **README.md** (3.8KB, 133行)
   - 文档导航
   - 学习建议
   - 快速开始指南

### 🎯 如何使用这些文档

#### 第一阶段：快速浏览（1-2小时）
1. 阅读 **docs/README.md** 了解整体结构
2. 浏览**项目概述**和**核心架构设计**章节
3. 理解项目的定位和核心特点

#### 第二阶段：深入学习（3-5小时）
1. 详细阅读**核心模块解析**章节：
   - Agent 模块（BaseAgent → ReActAgent → ToolCallAgent → Manus）
   - Tool 模块（各种工具的实现）
   - LLM 模块（如何与大模型交互）
   - Memory 模块（记忆管理）
   - Flow 模块（多 Agent 协作）

2. 边读边看代码：
   ```bash
   # 查看核心 Agent 实现
   cat app/agent/manus.py
   
   # 查看工具实现
   cat app/tool/python_execute.py
   cat app/tool/browser_use_tool.py
   
   # 查看 LLM 客户端
   cat app/llm.py
   ```

#### 第三阶段：实践操作（2-3小时）
1. 配置并运行项目：
   ```bash
   # 复制配置文件
   cp config/config.example.toml config/config.toml
   
   # 编辑配置，添加你的 API key
   # 然后运行
   python main.py
   ```

2. 尝试不同的任务：
   - 简单任务：让 Agent 写一个 Hello World
   - 中等任务：让 Agent 搜索信息并生成报告
   - 复杂任务：让 Agent 创建一个简单的网页

#### 第四阶段：面试准备（2-3小时）
1. 重点阅读**面试要点总结**章节
2. 准备以下问题的答案：
   - 项目的核心价值是什么？
   - ReAct 模式是如何实现的？
   - 如何管理 Agent 的记忆？
   - 工具调用的并发控制如何实现？
   - 沙箱的安全性如何保证？

3. 准备项目扩展思路：
   - 如果让你优化这个项目，你会怎么做？
   - 如何降低 LLM 调用成本？
   - 如何提高 Agent 的执行效率？

### 💡 面试话术建议

**介绍项目时：**
> "我深入研究了 OpenManus 这个开源 AI Agent 框架。它是由 MetaGPT 团队开发的通用型智能体系统，采用 ReAct（推理-行动-观察）模式，支持多种工具集成，包括 Python 代码执行、浏览器自动化、文件操作等。项目约 1.2 万行代码，采用分层架构设计，从 BaseAgent 到具体的 Manus Agent，展现了良好的可扩展性。"

**讨论技术细节时：**
> "在 Agent 设计上，OpenManus 使用了状态机模式管理执行状态，通过 Memory 类进行对话历史管理，并实现了基于 Token 计数的上下文窗口控制。工具系统采用统一接口设计，支持并发执行，通过 asyncio.gather 实现多工具并发调用。安全性方面，使用 Docker 沙箱隔离代码执行环境，限制资源使用和网络访问。"

**谈论项目亮点时：**
> "这个项目的亮点包括：1) 支持 MCP 协议，可以轻松集成第三方工具；2) 实现了完整的浏览器自动化能力；3) 提供了 Planning Flow 支持多 Agent 协作；4) 代码结构清晰，易于理解和扩展。我认为这是一个学习现代 LLM 应用开发的优秀范例。"

### 📊 学习检查清单

完成学习后，你应该能够回答：

- [ ] OpenManus 的核心架构是什么？
- [ ] ReAct 模式的三个步骤是什么？
- [ ] Agent 的状态机有哪些状态？
- [ ] 工具系统是如何设计的？
- [ ] LLM 客户端如何管理 Token？
- [ ] Memory 如何防止 Token 溢出？
- [ ] MCP 协议是什么？如何使用？
- [ ] 沙箱执行的安全措施有哪些？
- [ ] Planning Flow 如何实现多 Agent 协作？
- [ ] 项目有哪些可以改进的地方？

### 🚀 下一步

1. **深入阅读源码**：从 main.py 开始，逐步理解每个模块
2. **尝试贡献**：找一个小的改进点，提交 PR
3. **实践应用**：用 OpenManus 解决一个实际问题
4. **技术分享**：写博客或做技术分享，加深理解

---

## English Instructions

### 📚 Documentation Overview

To help you deeply understand the OpenManus project and perform well in interviews, I've created the following documentation:

1. **OpenManus项目深度解析.md** (42KB, 1478 lines)
   - Most comprehensive Chinese technical documentation
   - Covers everything from basics to advanced topics
   - Includes interview Q&A

2. **OpenManus-Project-Deep-Dive.md** (29KB, 959 lines)
   - Complete English technical documentation
   - Suitable for international scenarios
   - Content corresponds to the Chinese version

3. **README.md** (3.8KB, 133 lines)
   - Documentation navigation
   - Learning suggestions
   - Quick start guide

### 🎯 How to Use These Documents

#### Phase 1: Quick Overview (1-2 hours)
1. Read **docs/README.md** to understand the structure
2. Browse **Project Overview** and **Core Architecture** sections
3. Understand project positioning and core features

#### Phase 2: Deep Learning (3-5 hours)
1. Read **Core Modules** in detail:
   - Agent module (BaseAgent → ReActAgent → ToolCallAgent → Manus)
   - Tool module (various tool implementations)
   - LLM module (how to interact with LLMs)
   - Memory module (memory management)
   - Flow module (multi-agent collaboration)

2. Read while examining code:
   ```bash
   # View core Agent implementation
   cat app/agent/manus.py
   
   # View tool implementations
   cat app/tool/python_execute.py
   cat app/tool/browser_use_tool.py
   
   # View LLM client
   cat app/llm.py
   ```

#### Phase 3: Hands-on Practice (2-3 hours)
1. Configure and run the project:
   ```bash
   # Copy configuration
   cp config/config.example.toml config/config.toml
   
   # Edit config, add your API key
   # Then run
   python main.py
   ```

2. Try different tasks:
   - Simple: Ask Agent to write Hello World
   - Medium: Ask Agent to search and generate a report
   - Complex: Ask Agent to create a simple webpage

#### Phase 4: Interview Preparation (2-3 hours)
1. Focus on **Interview Key Points** section
2. Prepare answers for:
   - What is the core value of the project?
   - How is ReAct pattern implemented?
   - How is Agent memory managed?
   - How is concurrent tool execution implemented?
   - How is sandbox security ensured?

3. Prepare extension ideas:
   - How would you optimize this project?
   - How to reduce LLM call costs?
   - How to improve Agent execution efficiency?

### 💡 Interview Speaking Points

**When introducing the project:**
> "I've deeply studied OpenManus, an open-source AI Agent framework. It's developed by the MetaGPT team as a general-purpose agent system using the ReAct (Reasoning-Acting-Observing) pattern. It supports multiple tool integrations including Python execution, browser automation, and file operations. The project has about 12,000 lines of code with a layered architecture from BaseAgent to the concrete Manus Agent, demonstrating excellent extensibility."

**When discussing technical details:**
> "In Agent design, OpenManus uses a state machine pattern for execution state management, a Memory class for conversation history, and token-based context window control. The tool system uses a unified interface design with concurrent execution support via asyncio.gather. For security, it uses Docker sandbox isolation with resource limits and network access control."

**When discussing project highlights:**
> "The project highlights include: 1) MCP protocol support for easy third-party tool integration; 2) Complete browser automation capabilities; 3) Planning Flow for multi-agent collaboration; 4) Clean code structure, easy to understand and extend. I believe this is an excellent example for learning modern LLM application development."

### 📊 Learning Checklist

After completing your study, you should be able to answer:

- [ ] What is OpenManus's core architecture?
- [ ] What are the three steps of ReAct pattern?
- [ ] What states are in the Agent state machine?
- [ ] How is the tool system designed?
- [ ] How does the LLM client manage tokens?
- [ ] How does Memory prevent token overflow?
- [ ] What is MCP protocol? How to use it?
- [ ] What security measures does sandbox execution have?
- [ ] How does Planning Flow implement multi-agent collaboration?
- [ ] What improvements could be made to the project?

### 🚀 Next Steps

1. **Deep dive into source code**: Start from main.py, understand each module
2. **Try contributing**: Find a small improvement, submit a PR
3. **Practical application**: Use OpenManus to solve a real problem
4. **Technical sharing**: Write a blog or give a tech talk to deepen understanding

---

## 联系与支持 / Contact & Support

- **GitHub Issues**: https://github.com/FoundationAgents/OpenManus/issues
- **Discord**: https://discord.gg/DYn29wFk9z
- **Email**: mannaandpoem@gmail.com

祝你学习顺利，面试成功！🎉
Good luck with your learning and interviews! 🎉
