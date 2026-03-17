# Interview Coach - 深度面试准备教练

[English](./README_en.md) | 中文

<p align="center">
  <img src="./docs/images/logo.png" alt="Interview Coach Logo" width="200"/>
</p>

> 基于 AI 的深度面试准备教练，专注技术/互联网行业

## 概述

Interview Coach 是一款基于 Claude Code 的 AI 面试辅导 Skill，能够帮助技术候选人深度准备面试。它通过以下方式提升你的面试表现：

- 📄 **简历深度分析** - 挖掘简历中的真实信号，识别潜在风险点
- 🔍 **实时市场情报** - 联网获取当前岗位市场需求和业界动态
- 💬 **1对1挖掘对话** - 通过追问发现你的真实能力边界
- 📊 **定制化面试报告** - 输出优势/劣势矩阵、面试题预测、学习路径

## 功能特性

### 核心能力

- **候选人画像构建** - 综合简历、对话、市场数据生成完整画像
- **智能问题挖掘** - 8-12轮深度追问，探测真实技术深度
- **实时行业对标** - 基于最新招聘数据给出针对性建议
- **面试题预测** - 根据个人背景生成定制化面试题库

### 支持方向

- 后端开发（Java/Go/Python/Node.js）
- 前端开发（React/Vue/Angular）
- 算法/AI/机器学习
- 数据工程师
- 全栈工程师

### 目标公司类型

- 🏢 大厂（BAT/字节/美团等）
- 🚀 创业公司
- 🌍 外企（英语面试）

## 快速开始

### 安装

1. 克隆本仓库：
```bash
git clone https://github.com/your-username/interview-coach.git
cd interview-coach
```

2. 安装依赖（可选）：
```bash
pip install -r requirements.txt
```

### 使用方法

在 Claude Code 中加载此 Skill：

```
/skill interview-coach
```

或者直接触发关键词：
- "帮我准备面试"
- "分析我的简历"
- "面试辅导"
- "我要准备面试"

## 项目结构

```
interview-coach/
├── SKILL.md                 # 核心 Skill 定义
├── README.md                # 项目介绍
├── LICENSE                  # MIT 许可证
├── references/              # 参考文档
│   ├── excavation-guide.md  # 挖掘策略指南
│   ├── question-bank.md    # 面试题库框架
│   ├── evaluation-rubric.md # 评估框架
│   ├── learning-roadmap.md # 学习路径
│   └── web-research-guide.md # 联网检索指南
├── examples/                # 使用示例
├── docs/                    # 详细文档
├── tests/                   # 测试文件
└── .github/                 # CI/CD 配置
```

## 文档

- [SKILL.md](./SKILL.md) - 完整的 Skill 定义和执行流程
- [references](./references/) - 详细的参考指南
- [docs](./docs/) - 扩展文档和使用教程

## 执行流程

```
┌─────────────────┐
│  Phase 0: 启动   │  收集简历和目标职位
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 1: 简历解析 │  构建候选人画像
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 1.5: 检索  │  联网获取市场数据
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 2: 初步反馈 │  3-5句话第一印象
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 3: 深度挖掘│  8-12轮追问
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 4: 生成报告 │  完整面试准备报告
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 5: 持续交互│  深化学习和模拟面试
└─────────────────┘
```

## 输出示例

详见 [examples](./examples/) 目录

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

本项目基于 MIT 许可证开源 - 详见 [LICENSE](./LICENSE) 文件

## 致谢

- Claude Code - 提供 AI 能力支持
- 所有贡献者和测试用户
