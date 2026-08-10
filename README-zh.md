# 分析优先模式 Skill（Analysis-Only-Mode Skill）

[English Documentation](README.md)

这是一个面向 Codex 的专用技能，专注于问题分析、需求理解、代码审查和解决方案推荐，不修改文件，也不生成实现代码。

## 快速开始

使用 Skills CLI 安装并使用：

```bash
# 通过 Skills CLI 安装
npx skills add rookiefishs/analysis-only-mode-skills

# 或全局安装
npx skills add rookiefishs/analysis-only-mode-skills -g
```

安装后，使用以下命令激活：
```
/analysis-only-mode

我想分析我的代码架构
```

## 安装

使用 Skills CLI 安装此技能：

```bash
npx skills add rookiefishs/analysis-only-mode-skills
```

或全局安装：

```bash
npx skills add rookiefishs/analysis-only-mode-skills -g
```

## 描述

此技能创建了一个"分析优先"模式，Codex 在此模式下专注于：
- 理解和确认用户需求
- 分析问题并提供解决方案
- 代码审查和建议
- 架构设计讨论
- 技术方案评估

## 适用场景

在以下情况下使用此技能：
- **需求理解阶段**：在实施之前需要澄清和确认需求
- **问题诊断阶段**：分析问题或错误时
- **代码审查阶段**：请求代码分析和改进建议时
- **架构设计阶段**：讨论系统架构和设计模式时
- **技术方案评估**：比较不同技术方法时

## 如何使用

### 方式 1：命令行
```
/analysis-only-mode

我想优化照片加载性能
```

### 方式 2：自然语言
```
进入分析优先模式，帮我分析这个问题
```

## 工作流程

激活此技能后，Codex 将遵循以下步骤：

1. **确认理解**：简要重述目标；只有歧义会改变分析结果时才追问
2. **阅读相关代码**：检查相关文件以理解上下文
3. **问题分析**：识别潜在问题和根本原因
4. **解决方案建议**：提供解决方案思路和实施步骤
5. **确认和澄清**：根据需要提出澄清问题

## 此技能不做什么

在分析优先模式下，Codex 不会：
- ❌ 生成任何代码（包括示例代码或伪代码）
- ❌ 直接修改文件
- ❌ 执行会修改文件、服务、数据库、账号或外部状态的命令
- ❌ 把未经验证的假设写成确定事实

## 此技能会做什么

在分析优先模式下，Codex 会：
- ✅ 阅读和分析文件
- ✅ 搜索代码模式
- ✅ 列出目录
- ✅ 查看诊断信息
- ✅ 提供基于文本的解释和建议
- ✅ 创建流程图或架构图（使用 Markdown）
- ✅ 提出澄清问题

## 退出分析模式

要退出分析模式并允许代码生成：

```
分析完成，现在请帮我实现方案 1
```

Codex 将恢复正常的实现行为。

## 作者

创建者：**WangZhiYu**

## 许可证

MIT License - 详见 [LICENSE](LICENSE)

## 文件说明

- `skill/SKILL.md` - Skill 核心文档
- `skill/agents/openai.yaml` - Codex 界面元数据
- `README.md` - 英文介绍文档
- `README-zh.md` - 中文介绍文档（本文件）
- `LICENSE` - MIT 许可证

---

English Documentation | [中文文档](README-zh.md)
