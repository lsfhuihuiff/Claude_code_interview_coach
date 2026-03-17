# Interview Coach - AI-Powered Interview Preparation

> Chinese | [English](./README_en.md)

An AI-powered interview preparation coach specialized for tech/Internet industry candidates.

## Overview

Interview Coach is a Claude Code Skill that helps technical candidates prepare for interviews deeply. It works by:

- 📄 **Resume Deep Analysis** - Extract real signals from your resume, identify potential risks
- 🔍 **Real-time Market Intelligence** - Fetch current job market demands and industry trends
- 💬 **1-on-1 Discovery Dialogue** - Through follow-up questions to discover your true capability boundaries
- 📊 **Customized Interview Report** - Output strength/weakness matrix, interview question predictions, learning paths

## Features

### Core Capabilities

- **Candidate Profile Building** - Comprehensive profile from resume, dialogue, and market data
- **Smart Question Mining** - 8-12 rounds of deep questioning to probe true technical depth
- **Real-time Industry Benchmarking** - Targeted advice based on latest recruitment data
- **Interview Question Prediction** - Custom question bank based on your background

### Supported Directions

- Backend Development (Java/Go/Python/Node.js)
- Frontend Development (React/Vue/Angular)
- Algorithm/AI/Machine Learning
- Data Engineering
- Full-stack Engineering

### Target Company Types

- 🏢 Big Tech (BAT/ByteDance/Meituan, etc.)
- 🚀 Startup
- 🌍 Foreign Enterprise (English Interview)

## Quick Start

### Installation

1. Clone this repository:
```bash
git clone https://github.com/your-username/interview-coach.git
cd interview-coach
```

2. Install dependencies (optional):
```bash
pip install -r requirements.txt
```

### Usage

Load this Skill in Claude Code:

```
/skill interview-coach
```

Or trigger with keywords:
- "帮我准备面试" (Help me prepare for interview)
- "分析我的简历" (Analyze my resume)
- "面试辅导" (Interview coaching)
- "我要准备面试" (I want to prepare for interview)

## Project Structure

```
interview-coach/
├── SKILL.md                 # Core Skill definition
├── README.md                # Chinese README
├── README_en.md             # English README
├── LICENSE                  # MIT License
├── references/              # Reference documents
│   ├── excavation-guide.md  # Excavation strategy guide
│   ├── question-bank.md    # Question bank framework
│   ├── evaluation-rubric.md # Evaluation framework
│   ├── learning-roadmap.md # Learning roadmap
│   └── web-research-guide.md # Web research guide
├── examples/                # Usage examples
├── docs/                    # Extended documentation
├── tests/                   # Test files
├── .github/                 # CI/CD configuration
└── pyproject.toml          # Python project config
```

## Documentation

- [SKILL.md](./SKILL.md) - Complete Skill definition and execution flow
- [references](./references/) - Detailed reference guides
- [docs](./docs/) - Extended documentation and tutorials

## Execution Flow

```
┌─────────────────┐
│  Phase 0: Start │  Collect resume and target position
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 1: Resume  │  Build candidate profile
│     Analysis    │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 1.5: Search│ Fetch market data
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 2: Initial│  3-5 sentence first impression
│    Feedback     │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 3: Deep   │  8-12 rounds of follow-up
│   Discovery     │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 4: Report │  Complete interview prep report
│   Generation    │
└────────┬────────┘
         ▼
┌─────────────────┐
│ Phase 5: Ongoing│  Deepen learning & mock interview
│  Interaction    │
└─────────────────┘
```

## Contributing

Issues and Pull Requests are welcome!

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.
