# Container Isolation Marketplace

A Claude Code marketplace providing secure, isolated development environments using Apple Container technology.

## Installation

```bash
/plugin marketplace add penguinmd/claude-container-isolation-marketplace
```

## Included Plugins

### container-isolation

Create secure, isolated development environments using Apple Container technology for safe Claude Code execution.

**Repository:** https://github.com/penguinmd/claude-container-isolation

**Features:**
- Playground mode (maximum security)
- Development mode (minimal restrictions)
- Custom mode (user-specified configuration)
- Container management commands

## Slash Commands

After installation, the following slash commands will be available:

- `/isolated-setup` - Interactive setup with mode selection
- `/isolated-playground` - Set up Playground mode (maximum security)
- `/isolated-dev` - Set up Development mode (minimal restrictions)
- `/isolated-custom` - Set up Custom mode
- `/container-status` - Check container status
- `/container-shell` - Enter interactive shell
- `/container-stop` - Stop the container

## License

MIT
