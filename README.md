# Analysis-Only-Mode Skill

[中文文档](README-zh.md)

A Codex skill for problem analysis, requirement understanding, code review, and solution recommendations without modifying files or generating implementation code.

## Quick Start

Install and use this skill in seconds:

```bash
# Install via Skills CLI
npx skills add rookiefishs/analysis-only-mode-skills

# Or install globally
npx skills add rookiefishs/analysis-only-mode-skills -g
```

Once installed, activate with:
```
/analysis-only-mode

I want to analyze my code architecture
```

## Installation

Install this skill using the Skills CLI:

```bash
npx skills add rookiefishs/analysis-only-mode-skills
```

Or install globally:

```bash
npx skills add rookiefishs/analysis-only-mode-skills -g
```

## Description

This skill creates an "analysis-first" mode where Codex focuses on:
- Understanding and confirming user requirements
- Analyzing problems and providing solutions
- Code review and suggestions
- Architecture design discussions
- Technical solution evaluation

## When to Use

Use this skill in the following situations:
- **Requirement Understanding Phase**: When you need to clarify and confirm requirements before implementation
- **Problem Diagnosis Phase**: When analyzing issues or bugs
- **Code Review Phase**: When requesting code analysis and improvement suggestions
- **Architecture Design Phase**: When discussing system architecture and design patterns
- **Technical Solution Evaluation**: When comparing different technical approaches

## How to Use

### Option 1: Command Line
```
/analysis-only-mode

I want to optimize photo loading performance
```

### Option 2: Natural Language
```
Enter analysis-only mode and help me analyze this problem
```

## Workflow

When this skill is activated, Codex will follow these steps:

1. **Confirm Understanding**: Rephrase the objective briefly and ask only when ambiguity would change the analysis
2. **Read Relevant Code**: Examine related files to understand context
3. **Problem Analysis**: Identify potential issues and root causes
4. **Solution Recommendations**: Provide solution approaches and implementation steps
5. **Confirm and Clarify**: Ask clarifying questions as needed

## What This Skill Does NOT Do

In analysis-only mode, Codex will NOT:
- ❌ Generate any code (including example or pseudo code)
- ❌ Directly modify files
- ❌ Execute commands that modify files, services, databases, accounts, or external state
- ❌ Present unverified assumptions as confirmed facts

## What This Skill Does

In analysis-only mode, Codex will:
- ✅ Read and analyze files
- ✅ Search code patterns
- ✅ List directories
- ✅ View diagnostic information
- ✅ Provide text-based explanations and recommendations
- ✅ Create flowcharts or architecture diagrams (using Markdown)
- ✅ Ask clarifying questions

## Exiting Analysis Mode

To exit analysis mode and allow code generation:

```
Analysis complete, now please help me implement solution 1
```

Codex will then resume normal implementation behavior.

## Author

Created by **WangZhiYu**

## License

MIT License - see [LICENSE](LICENSE) for details

---

[中文文档](README-zh.md) | English Documentation
