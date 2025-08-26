# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
# Setup (create virtual environment and install dependencies)
uv venv
source .venv/bin/activate
uv pip install -e .

# Run the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_document.py

# Run specific test method
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_docx
```

## MCP Architecture

This is a **Model Context Protocol (MCP) server** that exposes document processing and mathematical tools to AI assistants like Claude Code. The MCP protocol enables Claude Code to dynamically call these tools during conversations.

### How MCP Enhances Claude Code

**MCP Client-Server Relationship:**
- Claude Code acts as an **MCP client** that can discover and invoke tools from this server
- The server runs independently and exposes tools via the MCP protocol
- This enables Claude Code to perform document conversions, calculations, and other specialized tasks in real-time
- Tools are dynamically available - no need to copy/paste code or manually process files

**Key Benefits for Code Generation:**
- **Live tool execution**: Claude Code can convert documents, perform calculations, and process files during conversations
- **Type-safe interfaces**: Pydantic models ensure proper parameter validation
- **Rich descriptions**: Tools include detailed usage guidance and examples
- **Extensible**: New tools can be added to expand Claude Code's capabilities

### Core Architecture

**FastMCP Server Pattern:**
```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("server_name")
mcp.tool()(function_name)  # Register tools
mcp.run()  # Start server
```

**Tool Registration:** Functions are registered as MCP tools using the `@mcp.tool()` decorator. The server automatically exposes these as callable tools to MCP clients.

**Main Server:** `main.py` creates a FastMCP instance named "docs" and registers tools from the `tools/` package.

## Tool Definition Standards

### Function Signature Pattern
```python
from pydantic import Field

def tool_name(
    param1: type = Field(description="Detailed parameter description"),
    param2: type = Field(description="What this parameter does")
) -> ReturnType:
    """Comprehensive tool description.
    
    Detailed explanation of functionality and behavior.
    
    When to use:
    - Specific use case 1
    - Specific use case 2
    
    Examples:
    >>> tool_name(example_input)
    expected_output
    """
    # Implementation
```

### Documentation Requirements
- **First line:** One-line summary of what the tool does
- **Body:** Detailed explanation of functionality and behavior
- **When to use:** Explicit guidance on appropriate use cases
- **Examples:** Working code examples with expected outputs
- **Parameters:** Use Pydantic `Field()` with descriptive explanations

### Current Tool Categories
- **Document Processing:** `tools/document.py` - Converts binary document data (PDF, DOCX) to markdown using MarkItDown
- **Mathematics:** `tools/math.py` - Basic mathematical operations with precise numerical handling

## Test Patterns

**Test Structure:** Tests are organized in classes (e.g., `TestBinaryDocumentToMarkdown`) with fixture-based testing.

**Fixture Management:** Test fixtures are stored in `tests/fixtures/` directory. Tests verify fixture existence before use.

**Document Testing Pattern:**
```python
# Load binary fixture
with open(self.FIXTURE_PATH, "rb") as f:
    binary_data = f.read()

# Test conversion
result = tool_function(binary_data, file_type)

# Verify output format and content
assert isinstance(result, str)
assert len(result) > 0
assert markdown_indicators_present(result)
```

## Dependencies

**Core MCP:** `mcp[cli]==1.8.0` - Model Context Protocol framework
**Document Processing:** `markitdown[docx,pdf]>=0.1.1` - Handles document-to-markdown conversion
**Validation:** `pydantic>=2.11.3` - Type validation and Field descriptions
**Testing:** `pytest>=8.3.5` - Test framework

## Adding New Tools

1. Create function in appropriate `tools/` module
2. Use proper type hints and Pydantic Field descriptions
3. Follow docstring format with examples and usage guidance
4. Register in `main.py` with `mcp.tool()(function_name)`
5. Add comprehensive tests with fixtures if needed
6. Test conversion handles edge cases and produces valid output