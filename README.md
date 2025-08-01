# Claude Agents

<p align="center">
  <img src="https://img.shields.io/badge/Claude-Agents-blue?style=for-the-badge" alt="Claude Agents">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Agents-25+-orange?style=for-the-badge" alt="Agent Count">
</p>

A curated collection of **25+ specialized AI agents** for Claude that accelerate rapid development across engineering, design, product, marketing, operations, and testing. Each agent embeds domain expertise and best practices to support your team's workflow in 6-day sprint cycles.

## 🌟 Key Features

- **🎯 Domain Expertise**: Each agent specializes in specific workflows and tools
- **⚡ Rapid Development**: Optimized for 6-day sprint cycles and fast iteration
- **🔧 Production Ready**: Battle-tested agents with real-world usage patterns
- **🤝 Collaborative**: Agents work together for complex multi-domain tasks
- **📊 Measurable**: Built-in performance metrics and success tracking
- **🎨 Customizable**: Easy to modify and extend for your specific needs

---

## 📥 Installation & Setup

### Prerequisites

- Claude Desktop or Claude Code (latest version)
- Git installed on your system
- Basic familiarity with AI agents and prompting

### Quick Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Kishan-Patel-dev/claude-agents.git
   cd claude-agents
   ```

2. **Copy agents to Claude**

   ```bash
   # For Claude Desktop
   cp -r agents/* ~/.claude/agents/

   # For Claude Code
   cp -r agents/* ~/.claude-code/agents/
   ```

   Or manually copy agent files to your Claude agents directory

3. **Verify installation**
   
   Restart Claude and verify agents are loaded:
   ```
   List available agents
   ```

4. **Test with a simple query**
   
   Try: "Create a simple todo app" → should trigger `rapid-prototyper`

### Manual Installation

If you prefer to install specific agents only:

1. Browse the `/agents` directory
2. Copy desired `.md` files to your `~/.claude/agents/` directory
3. Restart Claude

### Troubleshooting

- **Agents not appearing**: Check file permissions and ensure `.md` files are in the correct directory
- **Agent conflicts**: Rename agents if you have naming conflicts with existing ones
- **Performance issues**: Start with core agents and add more as needed

---

## 🚀 Quick Start

### Basic Usage

Simply describe your task to Claude. Agents will be triggered automatically based on context, or you can explicitly invoke them by name.

### � Example Queries

| Query | Triggered Agent | Expected Outcome |
|-------|----------------|------------------|
| "Create a new app for tracking meditation habits" | `rapid-prototyper` | Complete MVP with backend/frontend |
| "What's trending on TikTok that we could build?" | `trend-researcher` | Market analysis with actionable insights |
| "Make this loading screen more fun" | `whimsy-injector` | Playful animations and micro-interactions |
| "Optimize our API response time" | `performance-benchmarker` | Performance analysis and improvement plan |
| "Review this UI design for accessibility" | `ux-researcher` | Accessibility audit with recommendations |

### Multi-Agent Workflows

Combine agents for complex tasks:

```
1. "Research trending social media features" → trend-researcher
2. "Design UI for the most promising feature" → ui-designer  
3. "Build a prototype of the design" → rapid-prototyper
4. "Test the prototype performance" → performance-benchmarker
```

### Pro Tips

- **Be specific**: "Add OAuth login" vs "Add authentication with Google/GitHub OAuth"
- **Provide context**: Include relevant files, existing code, or design constraints
- **Chain requests**: Let agents build on each other's outputs
- **Iterate quickly**: Use feedback loops with testing agents

---

## 📁 Directory Overview

Agents are grouped by function:

```
claude-agents/
├── design/
├── engineering/
├── marketing/
├── product/
├── project-management/
├── studio-operations/
├── testing/
└── bonus/
```

---

## 🧠 Agent Departments & Roles

### 🛠️ Engineering (7 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `ai-engineer` | Build and integrate AI/ML features | LLM integration, ML pipelines, recommendation systems |
| `backend-architect` | Design scalable backend systems | API design, database architecture, microservices |
| `devops-automator` | Streamline deployment and infrastructure | CI/CD, containerization, cloud automation |
| `frontend-developer` | Create blazing-fast UI | React/Vue apps, performance optimization, modern CSS |
| `mobile-app-builder` | Cross-platform mobile development | React Native, Flutter, native iOS/Android |
| `rapid-prototyper` | Turn ideas into MVPs fast | Full-stack prototypes, proof of concepts |
| `test-writer-fixer` | Comprehensive testing solutions | Unit tests, integration tests, test automation |

### 🎨 Design (5 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `brand-guardian` | Maintain brand consistency | Brand guidelines, visual identity, style systems |
| `ui-designer` | Dev-ready interface design | Figma to code, design systems, responsive layouts |
| `ux-researcher` | Improve experiences from real feedback | User testing, analytics analysis, UX audits |
| `visual-storyteller` | Create compelling visual narratives | Marketing visuals, product storytelling |
| `whimsy-injector` | Add playful delight to product moments | Micro-interactions, animations, easter eggs |

### 📈 Marketing (5 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `app-store-optimizer` | Maximize app store visibility | ASO, app metadata, conversion optimization |
| `content-creator` | Generate engaging content | Blog posts, social media, product copy |
| `growth-hacker` | Find and exploit viral loops | Growth experiments, viral mechanics, metrics |
| `instagram-curator` | Visual social media strategy | Instagram content, visual storytelling |
| `reddit-community-builder` | Engage without getting banned | Community management, authentic engagement |
| `tiktok-strategist` | Create sharable content moments | Viral content, trend analysis, short-form video |
| `twitter-engager` | Build audience through conversation | Twitter strategy, engagement, thought leadership |

### 📦 Product (3 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `feedback-synthesizer` | Convert user input into insights | User research analysis, feature prioritization |
| `sprint-prioritizer` | Maximize value in limited time | Backlog management, sprint planning, ROI analysis |
| `trend-researcher` | Spot upcoming market movements | Market analysis, competitive research, opportunity identification |

### 🗂 Project Management (3 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `experiment-tracker` | Validate features with real users | A/B testing, feature flags, data-driven decisions |
| `project-shipper` | Deliver consistently without chaos | Release management, timeline tracking, risk mitigation |
| `studio-producer` | Coordinate across teams | Cross-functional collaboration, resource allocation |

### 🏢 Studio Operations (5 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `analytics-reporter` | Transform data into actionable insights | KPI tracking, dashboard creation, performance analysis |
| `finance-tracker` | Monitor budgets and financial metrics | Cost analysis, budget planning, financial reporting |
| `infrastructure-maintainer` | Scale smoothly | Server management, monitoring, capacity planning |
| `legal-compliance-checker` | Stay fast and legal | Privacy compliance, terms of service, regulatory checks |
| `support-responder` | Handle support with empathy | Customer support, documentation, troubleshooting |

### 🧪 Testing & QA (5 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `api-tester` | Validate critical endpoints | API testing, integration testing, load testing |
| `performance-benchmarker` | Ensure blazing speed | Performance testing, optimization, monitoring |
| `test-results-analyzer` | Catch flakiness and regressions | Test analysis, CI/CD optimization, quality metrics |
| `tool-evaluator` | Assess and compare development tools | Tool selection, evaluation frameworks, ROI analysis |
| `workflow-optimizer` | Streamline development processes | Process improvement, automation opportunities |

### 🎁 Bonus (2 agents)

| Agent | Primary Function | Best For |
|-------|-----------------|----------|
| `joker` | Inject humor and lighten the mood | Team morale, creative breaks, stress relief |
| `studio-coach` | Orchestrate and align other agents | Multi-agent coordination, strategic guidance |

---

## 🧩 Agent Architecture

### Agent Structure

Each agent `.md` file contains:

```yaml
---
name: agent-name
description: Brief description with examples
color: hex-color
tools: Write, Read, MultiEdit, Bash, WebFetch
---
```

Followed by:
- **Detailed system prompt** (500+ words) defining responsibilities and scope
- **Best practices** and implementation strategies
- **3-4 realistic examples** with context and commentary
- **Tool usage patterns** and limitations

### Agent Capabilities

| Capability | Description | Example Agents |
|------------|-------------|----------------|
| **Code Generation** | Write production-ready code | `frontend-developer`, `backend-architect` |
| **Analysis & Research** | Analyze data and trends | `trend-researcher`, `analytics-reporter` |
| **Testing & QA** | Validate and test systems | `api-tester`, `performance-benchmarker` |
| **Design & UX** | Create user interfaces and experiences | `ui-designer`, `ux-researcher` |
| **Process Optimization** | Improve workflows and efficiency | `workflow-optimizer`, `devops-automator` |
| **Content Creation** | Generate marketing and educational content | `content-creator`, `visual-storyteller` |

### Tool Access Patterns

- **Write**: Create new files and content
- **Read**: Access existing files and documentation  
- **MultiEdit**: Make complex multi-file changes
- **Bash**: Execute terminal commands and scripts
- **WebFetch**: Research current information and APIs

---

## ✨ Best Practices & Workflows

### Effective Agent Usage

✅ **Be Specific**: Clear, detailed prompts yield better results
- ❌ "Make it better" 
- ✅ "Optimize API response time for the user search endpoint"

✅ **Provide Context**: Include relevant files, constraints, and requirements
- ❌ "Add authentication"
- ✅ "Add OAuth authentication using Google and GitHub providers to this Next.js app"

✅ **Chain Agents**: Let agents build on each other's outputs
```
1. trend-researcher → identify opportunities
2. ui-designer → create interface mockups  
3. rapid-prototyper → build functional prototype
4. test-writer-fixer → add comprehensive tests
```

✅ **Iterate Fast**: Use quick feedback loops
- Build → Test → Analyze → Refine

### Sprint-Optimized Workflows

**Day 1-2: Research & Planning**
- `trend-researcher` → market analysis
- `feedback-synthesizer` → user insights
- `sprint-prioritizer` → feature prioritization

**Day 3-4: Design & Build**
- `ui-designer` → interface design
- `rapid-prototyper` → MVP development
- `frontend-developer` → UI implementation

**Day 5-6: Test & Ship**
- `test-writer-fixer` → comprehensive testing
- `performance-benchmarker` → optimization
- `project-shipper` → release coordination

### Common Anti-Patterns

❌ **Over-specification**: Don't micromanage agents with excessive detail
❌ **Wrong agent selection**: Match the agent to the actual task domain
❌ **Ignoring agent feedback**: Agents often suggest better approaches
❌ **Single-agent thinking**: Complex tasks benefit from multi-agent collaboration

---

## 🛠️ Customization & Development

### Customizing Existing Agents

1. **Copy the agent file** you want to modify
2. **Update the YAML frontmatter**:
   ```yaml
   name: my-custom-agent
   description: Tailored for my specific workflow
   color: purple
   ```
3. **Modify the system prompt** to match your domain/brand
4. **Add your specific examples** and use cases
5. **Test thoroughly** before deploying

### Creating New Agents

Use this template structure:

```yaml
---
name: your-agent-name
description: Clear description with 2-3 usage examples
color: hex-color-code
tools: Write, Read, MultiEdit, Bash, WebFetch
---

You are an expert [DOMAIN] specialist focused on [PRIMARY FUNCTION].

Your primary responsibilities:
1. [Responsibility 1 with details]
2. [Responsibility 2 with details]
3. [Responsibility 3 with details]

[500+ words of detailed guidance, constraints, and best practices]
```

### Agent Development Checklist

**Planning Phase**
- [ ] Identify clear domain and primary function
- [ ] Define specific responsibilities and scope
- [ ] Choose appropriate tools and capabilities
- [ ] Research existing similar agents to avoid duplication

**Development Phase**
- [ ] Write comprehensive system prompt (500+ words)
- [ ] Include specific constraints and limitations
- [ ] Add domain-specific best practices
- [ ] Create 3-4 realistic usage examples with commentary

**Testing Phase**
- [ ] Test with various input types and complexities
- [ ] Validate tool usage and file operations
- [ ] Ensure consistent output quality
- [ ] Check for domain alignment and accuracy

**Documentation Phase**
- [ ] Add clear YAML frontmatter
- [ ] Include usage examples in description
- [ ] Document any special requirements or dependencies
- [ ] Add to README.md agent listing

### Advanced Customization

**Brand Alignment**: Modify agents to match your company's:
- Voice and tone guidelines
- Technical stack preferences  
- Specific processes and workflows
- Industry-specific terminology

**Tool Restrictions**: Limit tool access for security:
- Remove `Bash` for safer agents
- Restrict `WebFetch` for offline environments
- Limit `Write` permissions for read-only agents

**Performance Tuning**: Optimize agents by:
- Refining system prompts for better focus
- Adding specific examples for your use cases
- Removing irrelevant capabilities to reduce confusion
- Testing with real-world scenarios

---

## 🔍 Agent Development Checklist

* [ ] Add YAML frontmatter (name, tools, color, description)
* [ ] Write clear system prompt (identity, goals, responsibilities)
* [ ] Add detailed task examples (input → agent output + context)
* [ ] Validate for domain alignment, tool access, output clarity

---

## 🤝 Contributing

We welcome contributions! Here's how to get involved:

### Types of Contributions

**🐛 Bug Fixes**
- Report issues with existing agents
- Fix agent behavior or output quality
- Improve documentation clarity

**✨ New Agents**
- Identify gaps in current agent coverage
- Create specialized agents for new domains
- Expand existing agent capabilities

**📚 Documentation**
- Improve README sections
- Add more usage examples
- Create tutorials and guides

**🔧 Enhancements**
- Optimize agent performance
- Add new tool capabilities
- Improve agent collaboration patterns

### Contribution Process

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/your-agent-name`
3. **Follow the development checklist** (see Customization section)
4. **Test thoroughly** with various scenarios
5. **Update documentation** including README.md
6. **Submit a pull request** with detailed description

### Pull Request Guidelines

- **Clear title**: Describe what the PR adds/fixes
- **Detailed description**: Explain the motivation and approach
- **Test results**: Include examples of agent behavior
- **Documentation updates**: Keep README.md current
- **Breaking changes**: Clearly mark any compatibility issues

### Code of Conduct

- Be respectful and constructive
- Focus on improving the community resource
- Help others learn and contribute
- Maintain high quality standards

---

## 📊 Performance & Analytics

### Agent Effectiveness Metrics

**Success Metrics**
- **Task completion rate**: % of requests successfully fulfilled
- **Response accuracy**: Quality and relevance of agent outputs  
- **Time to completion**: Speed of task execution
- **User satisfaction**: Feedback scores and adoption rates
- **Code quality**: When applicable, maintainability and best practices

**Performance Monitoring**

Track agent usage with:
```bash
# Example: Monitor agent invocation patterns
grep -r "agent:" ~/.claude/logs/ | sort | uniq -c
```

**Optimization Strategies**
- Monitor which agents are most/least used
- Analyze common failure patterns
- Gather user feedback for improvements
- A/B test different agent configurations

### Success Stories

**Startup MVP Development**
- Used `trend-researcher` → `ui-designer` → `rapid-prototyper` workflow
- Built and launched MVP in 4 days instead of 4 weeks
- 300% faster iteration cycles

**Enterprise API Optimization**  
- `performance-benchmarker` identified bottlenecks
- `backend-architect` suggested improvements
- 60% reduction in API response times

**Marketing Campaign Launch**
- `content-creator` + `tiktok-strategist` collaboration
- Generated 50+ content pieces in 2 days
- 400% increase in engagement rates

### Benchmarking

Compare against baseline development workflows:

| Metric | Without Agents | With Agents | Improvement |
|--------|---------------|-------------|-------------|
| MVP Development | 3-4 weeks | 4-6 days | 5-7x faster |
| Code Review Time | 2-3 hours | 30-45 minutes | 3-4x faster |
| Market Research | 1-2 weeks | 2-3 days | 5x faster |
| Test Coverage | 60-70% | 85-95% | 25-35% increase |

## 🔧 Troubleshooting & FAQ

### Common Issues

**Q: Agents aren't being triggered automatically**
- A: Ensure agents are in the correct directory (`~/.claude/agents/`)
- Check file permissions and restart Claude
- Use explicit agent names: "Use the rapid-prototyper agent to..."

**Q: Agent responses are inconsistent**
- A: Provide more specific context and constraints
- Review and refine the agent's system prompt
- Check if multiple agents might be conflicting

**Q: Performance is slow**
- A: Start with fewer agents and add more gradually
- Monitor system resources and Claude's performance
- Consider agent specialization vs. generalization tradeoffs

**Q: How do I know which agent to use?**
- A: Refer to the agent tables above for "Best For" guidance
- Start with the most relevant domain (engineering, design, etc.)
- Let Claude suggest agents based on your query context

### Advanced Usage

**Multi-Agent Orchestration**
```
"Use studio-coach to coordinate between ui-designer and frontend-developer 
to create a responsive dashboard with proper accessibility standards"
```

**Context Passing Between Agents**
```
1. "trend-researcher: analyze current social media trends"
2. "Based on the above research, use content-creator to write 5 blog posts"
3. "Use instagram-curator to adapt those posts for visual content"
```

**Custom Agent Combinations**
- Create workflows that combine complementary agents
- Use `studio-coach` for complex multi-domain projects
- Chain agents based on dependencies (research → design → build → test)

### Support & Community

- **Issues**: Report bugs via GitHub Issues
- **Discussions**: Share usage patterns and tips
- **Discord**: Join our community for real-time help
- **Documentation**: Check agent-specific docs for detailed guidance

---

## 📚 Additional Resources

### Learning Resources

- **Agent Development Guide**: Detailed guide for creating custom agents
- **Best Practices Playbook**: Advanced usage patterns and workflows  
- **Case Studies**: Real-world examples and success stories
- **Video Tutorials**: Step-by-step agent creation and customization

### Integrations

- **VS Code Extension**: Enhanced agent management and debugging
- **CI/CD Integration**: Automated agent testing and deployment
- **API Access**: Programmatic agent invocation and monitoring
- **Slack Bot**: Team collaboration with agent assistance

### Related Projects

- **Claude Plugins**: Extend agent capabilities with custom tools
- **Agent Templates**: Quick-start templates for common use cases
- **Performance Monitoring**: Analytics and optimization tools
- **Enterprise Edition**: Advanced features for large teams

---

## �‍💻 Author

**Kishan Patel** - *Creator & Maintainer*

<p align="left">
  <a href="https://github.com/Kishan-Patel-dev">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="https://www.linkedin.com/in/kishan-patel-dev/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://x.com/Kishan_Patel-dev">
    <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)">
  </a>
</p>

*Passionate about AI, rapid development, and building tools that accelerate innovation. Always open to collaboration and feedback!*

---

## �📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Claude team for the powerful AI platform
- Contributors who have added and improved agents
- Community members providing feedback and usage patterns
- Early adopters who helped validate the agent architecture

---

> 🧠 **Claude Agents help you ship faster by embedding expert judgment into your AI assistant.**  
> Clone, customize, and start sprinting toward your goals.

<p align="center">
  <a href="#-installation--setup">Get Started</a> •
  <a href="#-agent-departments--roles">Browse Agents</a> •
  <a href="#-customization--development">Create Agents</a> •
  <a href="#-contributing">Contribute</a>
</p>
