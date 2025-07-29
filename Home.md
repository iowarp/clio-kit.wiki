
# Contributing to IoWarp MCPs

Thank you for your interest in contributing to the IoWarp MCPs project! This document provides guidelines for contributing new MCP servers and improvements to existing ones.

## Adding New MCPs

To add a new MCP server:

1. **Create directory**: Add your server to `mcps/YourNewServer/`
2. **Add pyproject.toml**: Include entry point like `your-server-mcp = "module:main"`
3. **That's it!** The launcher will auto-discover it

No manual mapping required - the system automatically finds all servers in the `mcps/` folder.

## Development Process

### Current Development Status

All MCP implementations follow this development lifecycle:

**Status Options:**
- active development: Core functionality being built
- descriptions: Needs description updates
- documentation: Ready for documentation phase
- testing: Ready for testing phase

### Getting Started

1. **Prerequisites**
   - Python 3.10 or higher
   - [uv](https://docs.astral.sh/uv/) package manager
   - Linux/macOS environment (for optimal compatibility)

2. **Clone and Setup**
   ```bash
   git clone https://github.com/iowarp/scientific-mcps.git
   cd scientific-mcps
   
   # Create and activate environment
   python3 -m venv mcp-server
   source mcp-server/bin/activate  # On macOS/Linux
   
   # Install uv
   pip install uv
   ```

3. **Install Dependencies**
   ```bash
   # Install all MCPs
   uv pip install --requirement pyproject.toml
   
   # Or install specific MCPs as needed
   ```

### MCP Server Structure

Each MCP server should follow this structure:

```
mcps/YourNewServer/
├── pyproject.toml          # Package configuration with entry point
├── README.md              # Server-specific documentation
├── src/
│   └── your_server/
│       ├── __init__.py
│       └── server.py      # Main server implementation
└── tests/                 # Test files
```

### Testing Your MCP

1. **Test with Universal Client:**
   ```bash
   # Install client dependencies
   uv pip install -r bin/requirements.txt
   
   # Run with your preferred LLM provider
   python bin/wrp.py --conf=bin/confs/Gemini.yaml
   ```

2. **Test Direct Server Execution:**
   ```bash
   cd mcps/YourNewServer
   uv run your-server-mcp
   ```

3. **Test with Unified Launcher:**
   ```bash
   uvx iowarp-mcps your-server
   ```

### Code Standards

- Follow Python PEP 8 style guidelines
- Include comprehensive docstrings
- Add type hints where appropriate
- Write tests for your MCP functionality
- Update documentation as needed

### Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-new-mcp`)
3. Make your changes
4. Test thoroughly
5. Commit your changes (`git commit -am 'Add YourNewServer MCP'`)
6. Push to the branch (`git push origin feature/your-new-mcp`)
7. Create a Pull Request

### Pull Request Guidelines

- Provide a clear description of the changes
- Include any relevant issue numbers
- Ensure all tests pass
- Update documentation if needed
- Follow the existing code style

## Support

For questions or help with contributions:

- Create an issue in the GitHub repository
- Check existing documentation in individual MCP README files
- Review the main project README for setup instructions

## MCP Implementation Guidelines

For detailed implementation guidance, see these focused guides:

- [MCP Architecture](mcp-architecture.md) - Understanding MCP protocol and components
- [Implementation Best Practices](implementation-best-practices.md) - Server patterns and error handling
- [Scientific Computing](scientific-computing.md) - Data handling and performance optimization
- [Testing Guidelines](testing-guidelines.md) - Unit and integration testing strategies
- [Documentation Standards](documentation-standards.md) - README requirements and code documentation
- [Security Considerations](security-considerations.md) - Input validation and resource limits
- [Performance Guidelines](performance-guidelines.md) - Async operations and memory management
- [Deployment Considerations](deployment-considerations.md) - Environment variables and Docker support
- [Monitoring and Logging](monitoring-logging.md) - Debugging and observability
- [Contributing Workflow](https://github.com/iowarp/iowarp-mcps/wiki/contribution%E2%80%90workflow) - Issue creation and development process

## License

By contributing to this project, you agree that your contributions will be licensed under the same license as the project.