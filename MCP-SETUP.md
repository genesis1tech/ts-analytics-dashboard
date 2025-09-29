# TS Analytics - Z.AI MCP Server Configuration

## Overview
This document explains how to set up and use Z.AI MCP servers as the default providers for vision and web searching in the TS Analytics project.

## Configuration

### Project-Level Configuration
The Z.AI servers are configured in `claude_mcp.json`:

```json
{
  "mcpServers": {
    "zai-mcp-server": {
      "command": "npx",
      "args": ["-y", "@z_ai/mcp-server"],
      "env": {
        "Z_AI_API_KEY": "17f684c517f44f25a4b5b55f5a50d169.4ZP6dUndW8phH1B0",
        "Z_AI_MODE": "ZAI"
      },
      "description": "Z.AI MCP server for vision and AI capabilities"
    },
    "web-search-prime": {
      "url": "https://api.z.ai/api/mcp/web_search_prime/mcp",
      "headers": {
        "Authorization": "Bearer 17f684c517f44f25a4b5b55f5a50d169.4ZP6dUndW8phH1B0"
      },
      "description": "Z.AI Web Search Prime for enhanced web searching"
    }
  }
}
```

### User-Level Configuration
The servers are also configured at user level in `~/.claude.json` for broader accessibility.

## Server Status

### Current Status (✓ Connected)
- **zai-mcp-server**: Vision and AI capabilities
- **web-search-prime**: Enhanced web searching

### Verification
```bash
claude mcp list
```

## Usage

### Web Search
The `web-search-prime` server is automatically used for web search operations. When you request web search functionality, Claude Code will prioritize this server over built-in web search.

### Vision Capabilities
The `zai-mcp-server` provides vision and AI capabilities for image analysis and other AI-powered features.

## Integration with Existing Servers

### AWS Servers
- **aws-core**: AWS Core functionality (✓ Connected)
- **aws-documentation**: AWS Documentation (✓ Connected)
- **aws-lambda-tool**: AWS Lambda Tool (✓ Connected)

### Development Servers
- **sequential-thinking**: Problem-solving assistance (✓ Connected)
- **context7**: Documentation and examples (✓ Connected)
- **memory**: Persistent memory storage (✓ Connected)

### Conflicting Servers (Disconnected)
- **fetch**: Web content fetching (✗ Failed to connect)
- **filesystem**: File system operations (✗ Failed to connect)
- **21st-dev**: Development tools (✗ Failed to connect)

## API Key Configuration

### Environment Variables
```bash
Z_AI_API_KEY=17f684c517f44f25a4b5b55f5a50d169.4ZP6dUndW8phH1B0
Z_AI_MODE=ZAI
```

### Authorization Header
```json
{
  "Authorization": "Bearer 17f684c517f44f25a4b5b55f5a50d169.4ZP6dUndW8phH1B0"
}
```

## Troubleshooting

### Common Issues
1. **Server not connected**: Check API key validity
2. **Permission errors**: Verify MCP configuration permissions
3. **Network issues**: Ensure internet connectivity for HTTP servers

### Verification Commands
```bash
# Check server status
claude mcp list

# Test web search functionality
# (Will automatically use web-search-prime)

# Test vision functionality
# (Will automatically use zai-mcp-server)
```

## Benefits

### Enhanced Web Search
- More comprehensive search results
- Better integration with AI capabilities
- Real-time information access

### Vision Capabilities
- Image analysis and understanding
- AI-powered visual processing
- Integration with other AI features

### Project Integration
- Seamless integration with existing AWS tools
- No disruption to current workflow
- Automatic prioritization of Z.AI services

## Next Steps

1. **Testing**: Verify all functionality works as expected
2. **Documentation**: Update team documentation
3. **Training**: Train team members on new capabilities
4. **Monitoring**: Monitor server performance and reliability

## Support

For issues with Z.AI MCP servers:
- Check server status with `claude mcp list`
- Verify API key configuration
- Consult Z.AI documentation for specific issues
- Contact project maintainers for project-specific issues