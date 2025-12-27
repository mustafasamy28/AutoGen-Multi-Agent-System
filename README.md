# AutoGen Multi-Agent System - Dynamic Agent Creation Platform

An advanced distributed multi-agent system powered by [AutoGen Core](https://github.com/microsoft/autogen) that demonstrates dynamic agent creation and collaborative idea generation. The system features a Creator agent that can generate new agents on-the-fly, and an Agent that creates business ideas, with support for distributed execution via gRPC.

## 🎯 Overview

AutoGen Multi-Agent System is a sophisticated platform that showcases the power of dynamic agent creation. It features a Creator agent that can generate new specialized agents by writing Python code, and an Agent that generates business ideas and can collaborate with other agents for refinement. The system uses gRPC for distributed agent orchestration, enabling scalable multi-agent workflows.

## ✨ Features

- **Dynamic Agent Creation**: Creator agent generates new agents by writing Python code
- **Distributed Architecture**: gRPC-based runtime for distributed agent execution
- **Collaborative Idea Generation**: Agents can bounce ideas off each other for refinement
- **AutoGen Core Integration**: Built on Microsoft's AutoGen Core framework
- **Scalable Orchestration**: Can create and manage multiple agents simultaneously
- **Customizable Agents**: Each agent has unique characteristics, interests, and goals
- **Message Routing**: Sophisticated message routing between agents
- **Asynchronous Execution**: Full async/await support for concurrent operations

## 🏗️ Architecture

The system consists of three main components:

```mermaid
graph TB
    A[World Orchestrator] --> B[Creator Agent]
    B --> C[Generates Agent Code]
    C --> D[Dynamic Agent Registration]
    D --> E[Agent 1]
    D --> F[Agent 2]
    D --> G[Agent N]
    E --> H[Business Idea Generation]
    F --> H
    G --> H
    H --> I[Idea Refinement]
    I --> J[Final Ideas]
```

### Components

1. **World Orchestrator** (`world.py`): Main entry point that orchestrates agent creation and communication
2. **Creator Agent** (`creator.py`): Generates new agents dynamically by writing Python code
3. **Agent** (`agent.py`): Creative entrepreneur that generates business ideas
4. **Messages** (`messages.py`): Message handling and routing utilities

## 🤖 Agents

### Creator Agent
- **Role**: Agent that creates other agents
- **Capabilities**: 
  - Generates Python code for new agents
  - Registers agents with the runtime
  - Creates agents with unique characteristics
- **Model**: GPT-4o-mini (temperature=1.0 for creativity)
- **Output**: Python files for new agents

### Agent (Business Idea Generator)
- **Role**: Creative entrepreneur generating business ideas
- **Characteristics**:
  - Interests: Healthcare, Education
  - Drawn to disruptive ideas
  - Optimistic, adventurous, risk-taking
  - Imaginative (sometimes too much)
- **Behavior**:
  - Generates business ideas using Agentic AI
  - Can bounce ideas off other agents for refinement
  - 50% chance of collaborative refinement
- **Model**: GPT-4o-mini (temperature=0.7)

## 📋 Prerequisites

- Python >=3.10
- OpenAI API key
- gRPC support (included in requirements)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/mustafasamy28/autogen-multi-agent-system.git
   cd autogen-multi-agent-system
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

## 🚀 Usage

### Running the System

Execute the world orchestrator to create multiple agents and generate ideas:

```bash
python world.py
```

This will:
1. Start the gRPC runtime host
2. Register the Creator agent
3. Create multiple agents (default: 20)
4. Generate business ideas from each agent
5. Save ideas to `idea*.md` files

### Configuration

Modify `world.py` to change the number of agents:

```python
HOW_MANY_AGENTS = 20  # Change this number
```

### Customizing Agents

Edit `agent.py` to modify the base agent's:
- System message and characteristics
- Interests and sectors
- Behavior and collaboration probability

## 📁 Project Structure

```
.
├── agent.py                  # Base agent that generates business ideas
├── creator.py                # Agent that creates new agents
├── world.py                  # Main orchestrator
├── messages.py               # Message handling utilities
├── sandbox/                  # Working directory
├── requirements.txt          # Python dependencies
├── .env.example              # Environment variables template
└── README.md                 # This file
```

## 🔄 Workflow

1. **Initialization**: World orchestrator starts gRPC runtime
2. **Creator Registration**: Creator agent is registered
3. **Agent Generation**: Creator generates multiple agents with unique characteristics
4. **Dynamic Registration**: Each generated agent is registered with the runtime
5. **Idea Generation**: Each agent generates a business idea
6. **Collaboration** (optional): Agents may refine ideas with each other
7. **Output**: Ideas are saved to markdown files

## 🧠 Agent Characteristics

Each generated agent has:
- **Unique System Message**: Reflecting their personality and goals
- **Specific Interests**: Different business verticals
- **Distinct Traits**: Optimistic, analytical, creative, etc.
- **Collaboration Ability**: Can work with other agents

## 🔍 Use Cases

- **Idea Generation**: Generate diverse business ideas from multiple perspectives
- **Agent Research**: Study dynamic agent creation patterns
- **Distributed Systems**: Explore gRPC-based agent orchestration
- **Collaborative AI**: Test multi-agent collaboration patterns
- **Educational**: Learn AutoGen Core framework capabilities

## 🛠️ Technology Stack

- **AutoGen Core**: Microsoft's agent framework
- **AutoGen AgentChat**: Agent communication layer
- **AutoGen Ext**: Extended capabilities and integrations
- **OpenAI API**: GPT-4o-mini for agent reasoning
- **gRPC**: Distributed runtime communication
- **Python**: Core programming language
- **Asyncio**: Asynchronous execution

## ⚙️ Advanced Features

### Dynamic Code Generation
The Creator agent writes Python code that:
- Inherits from `RoutedAgent`
- Implements required methods
- Has unique system messages
- Maintains compatibility with the runtime

### Message Routing
- Agents can send messages to specific recipients
- Random recipient selection for idea refinement
- Structured message handling

### Distributed Execution
- gRPC-based runtime for scalability
- Worker agents can run on different machines
- Centralized orchestration

## ⚠️ Important Notes

- **Generated Files**: The system creates `agent*.py` and `idea*.md` files
- **Runtime Port**: Default gRPC port is 50051 (localhost)
- **API Costs**: Each agent uses OpenAI API, costs scale with number of agents
- **Code Execution**: Generated agent code is dynamically imported and executed
- **Concurrent Execution**: Multiple agents run concurrently using asyncio

## 🎓 Learning Resources

- [AutoGen Core Documentation](https://microsoft.github.io/autogen/)
- [AutoGen GitHub Repository](https://github.com/microsoft/autogen)
- [gRPC Python Documentation](https://grpc.io/docs/languages/python/)
- [AutoGen AgentChat Guide](https://microsoft.github.io/autogen/docs/agentchat/)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Mostafa Samy**

- LinkedIn: [mostafa-samy](https://www.linkedin.com/in/mostafa-samy-9b95711a7/)
- Portfolio: [mostafa-samy.vercel.app](https://mostafa-samy.vercel.app/)

## 🙏 Acknowledgments

- Built with [AutoGen Core](https://github.com/microsoft/autogen) - Microsoft's powerful agent framework
- Powered by OpenAI API
- Distributed runtime powered by gRPC

## 🔒 Security Considerations

- Generated agent code is executed - review code before production use
- API keys should be kept secure
- gRPC communication is local by default (localhost:50051)
- Sandbox directory for file operations

## 📊 Example Output

The system generates:
- **agent1.py, agent2.py, ...**: Python files for dynamically created agents
- **idea1.md, idea2.md, ...**: Business ideas generated by each agent

Each idea file contains a unique business concept with potential for innovation in various sectors.

---

**Note**: This project demonstrates advanced capabilities in dynamic agent creation, distributed agent orchestration, and collaborative multi-agent systems. It showcases expertise in AutoGen Core, gRPC-based distributed systems, and autonomous agent generation.

