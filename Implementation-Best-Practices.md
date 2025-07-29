# Implementation Best Practices

## Server Implementation Pattern

All MCP servers should follow the established architectural pattern used throughout the project. See existing MCP implementations in the `mcps/` directory for reference examples.

### Standard Server Structure
```python
from mcp.server import Server
from mcp.types import Tool, TextContent

app = Server("your-server-name")

@app.list_tools()
async def handle_list_tools() -> list[Tool]:
    # Return available tools
    pass

@app.call_tool()
async def handle_call_tool(name: str, arguments: dict) -> list[TextContent]:
    # Handle tool execution
    pass

if __name__ == "__main__":
    app.run()
```

## Error Handling

Implement robust error handling by:

### Input Validation
- Validate all input parameters before processing
- Check for required parameters
- Validate parameter types and ranges
- Sanitize user inputs

### Exception Management
- Catch specific exceptions (FileNotFoundError, ValueError, etc.)
- Return meaningful error messages to users
- Log errors for debugging purposes
- Use appropriate HTTP status codes

### Example Error Handling
```python
@app.call_tool()
async def handle_call_tool(name: str, arguments: dict) -> list[TextContent]:
    try:
        if name == "process_file":
            file_path = arguments.get("file_path")
            if not file_path:
                raise ValueError("file_path parameter is required")
            
            # Process file
            result = await process_file(file_path)
            return [TextContent(type="text", text=result)]
            
    except FileNotFoundError:
        return [TextContent(type="text", text="Error: File not found")]
    except ValueError as e:
        return [TextContent(type="text", text=f"Error: {str(e)}")]
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        return [TextContent(type="text", text="An unexpected error occurred")]
```

## Resource Implementation

For data-focused MCPs, implement resources by:

### Resource Definition
- Define clear resource URIs and metadata
- Support appropriate MIME types for your data
- Implement efficient data reading mechanisms
- Provide descriptive resource names and descriptions

### Resource Example
```python
@app.list_resources()
async def handle_list_resources() -> list[Resource]:
    return [
        Resource(
            uri="file://data.csv",
            name="Dataset",
            description="Sample dataset for analysis",
            mimeType="text/csv"
        )
    ]

@app.read_resource()
async def handle_read_resource(uri: str) -> str:
    if uri == "file://data.csv":
        return await read_csv_file("data.csv")
```

## Tool Design Guidelines

### Clear Naming
- Use descriptive, action-oriented names
- Follow consistent naming conventions
- Avoid abbreviations unless widely understood

### Comprehensive Schemas
- Define complete input schemas with types
- Include descriptions for all parameters
- Specify required vs optional parameters
- Provide examples where helpful

### Example Tool Definition
```python
Tool(
    name="analyze_dataset",
    description="Perform statistical analysis on a dataset",
    inputSchema={
        "type": "object",
        "properties": {
            "file_path": {
                "type": "string",
                "description": "Path to the dataset file"
            },
            "analysis_type": {
                "type": "string",
                "enum": ["descriptive", "correlation", "regression"],
                "description": "Type of analysis to perform"
            },
            "columns": {
                "type": "array",
                "items": {"type": "string"},
                "description": "Specific columns to analyze (optional)"
            }
        },
        "required": ["file_path", "analysis_type"]
    }
)
```

## Code Organization

### Module Structure
- Separate concerns into different modules
- Use clear file and function names
- Follow Python package conventions
- Include proper `__init__.py` files

### Documentation
- Write comprehensive docstrings
- Include type hints
- Document complex logic with comments
- Provide usage examples