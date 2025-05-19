Starting from v0.10.2, 5ire supports triggering tool installations via the following protocol:  

```
app.5ire://install-tool#{base64-encoded_server_configuration}
```

**Example:**  
```
app.5ire://install-tool#ewogICJuYW1lIjogImlwLXF1ZXJ5IiwKICAidXJsIjogImh0dHBzOi8vbWNwLmhpZ3Jlc3MuYWkvbWNwLWlwLXF1ZXJ5L2Zkc2ZkazQzMjQyM2JhMmZkc2EiCn0=
```  

---

### Server Configuration Format  
A valid server configuration **must** include:  
- **`name`**:  
  - Contains only letters, hyphens, and numbers.  
  - Length > 1.  
  - Cannot start with a number or end with a hyphen.  
- **Either `url` or `command`** (choose one).  

**Optional fields**:  
- `args`  
- `env`  
- `headers`  

**Examples**:  
```json  
{
  "name": "ip-query",
  "url": "https://mcp.higress.ai/mcp-ip-query/fdsfdk432423ba2fdsa"
}
```  
```json
{
  "name": "Blender",
  "description": "A Blender MCP server enabling prompt-assisted 3D modeling, scene creation, and manipulation",
  "command": "uvx",
  "args": ["blender-mcp"]
}
```

https://github.com/user-attachments/assets/2592ca74-6386-4cbd-b0a1-b8b6bd035ca1



---

### Dynamic Parameters  
If your server requires user-provided parameters, use the following syntax in configuration fields (e.g., `args`, `env`, `headers`):  
`{{paramName@paramType::paramDescription}}`  

This syntax allows the application to identify parameters requiring user input and present appropriate interactive forms.  

**Example**:  
```json  
{
  "name": "file-system",
  "command": "npx",
  "description": "The server restricts operations to specified directories.",
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "{{dirs@list::Directories to access (trailing slash required).}}"
  ],
  "homepage": "https://github.com/modelcontextprotocol/servers"
}
```  

This configuration would generate the following parameter prompt:  
```json  
{
  "name": "dirs",
  "type": "list",
  "description": "Directories to access (trailing slash required)."
}
```  

**Rules**:  
- **`paramName`**: Must be unique within the configuration, using only letters and numbers. Cannot start with a number.  
- **`paramType`**: Supported types: `string`, `list`, `number`.  
- **`description`**: Optional.