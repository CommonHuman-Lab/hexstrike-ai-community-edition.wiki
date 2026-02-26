Adding new tools to HexStrike Community Edition requires a few simple steps.
We need to implement the MCP tool and the endpoint to go with it. 

MCP tool are located in:
- `mcp_tools/`

API endpoints are located in:
- `server_api/`

# How to implement HashID

> This is just an example, it's already there.

## Step 1 - Adding the file
First we have to profile the MCP Tool ([All Profiles](https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition/tree/master/mcp_tools)).
> If you are unsure where it belongs, ask on Discord.

HashId belongs in the `password_cracking` profile 

Create `hashid.py` in the respected folder
`mcp_tools/password_cracking/hashid.py`

## Step 2 - Tool Logic

Now that the file is placed correctly in `mcp_tools/password_cracking/hashid.py`, register the tool and connect it to the API.

> **Important**
The comment is what the LLMs are reading on how to use the tool, so ensure sufficient comment, look at the other tools for inspiration. 

hashid.py - source-code
``` python
# mcp_tools/password_cracking/hashid.py

from typing import Dict, Any

def register_hashid_tool(mcp, hexstrike_client, logger):

	@mcp.tool()
	def hashid(
		hash_value: str,
		additional_args: str = ""
	) -> Dict[str, Any]:
	
	"""
	Identify the type of a given hash value.
	.....<SNIP>.....
	"""
	
	data = {
		"hash_value": hash_value,
		"additional_args": additional_args
	}
	
	logger.info(f"🔍 Starting hash identification for: {hash_value}")
	
	result = hexstrike_client.safe_post("api/tools/password_cracking/hashid", data)
	
	if result.get("success"):
		logger.info(f"✅ Hash identification completed for {hash_value}")
	else:
		logger.error(f"❌ Hash identification failed for {hash_value}")
	
	return result
```

### 1. Registering MCP
Inside `register_hashid_tool`, we define the function and decorate it with:

```@mcp.tool()```

This decorator tells the MCP framework:
> "Expose this function as a callable tool inside the system."

Without this decorator, the function would exist, but MCP would not recognize or expose it.

---
### 2. Defining Interface

```python
def hashid(  
    hash_value: str,  
    additional_args: str = ""  
) -> Dict[str, Any]:
```

This defines:
- `hash_value` → the hash we want to identify
- `additional_args` → optional flags or parameters
- `Dict[str, Any]` → the tool returns structured JSON-like data

This structure ensures the tool can:
- Accept clean input from the AI layer
- Return consistent structured output

---
### 3. Preparing Payload

```python
data = {  
    "hash_value": hash_value,  
    "additional_args": additional_args  
}
```

We build a dictionary payload that matches what the backend endpoint expects.

This keeps:
- The MCP tool lightweight
- The heavy lifting delegated to the API

---

### 4. Observability

```python
logger.info(...)  
logger.error(...)
```

Logging serves two purposes:
- Tracks execution flow
- Helps debug failures

---

### 5. Calling API

```python
result = hexstrike_client.safe_post(  
    "api/tools/password_cracking/hashid",  
    data  
)
```

This sends the request to the backend service responsible for hash identification.

Key points:
- The MCP tool does **not** identify hashes itself.
- It acts as a controlled proxy between the AI layer and the backend service.
- `safe_post()` handles exceptions and ensures safe error handling.

---

### 6. Returning Result

`return result`

The tool simply returns the backend response.

This allows:
- The AI system to interpret the result
- The calling workflow to continue based on the hash type

## Step 3 - Add to INIT

Inside `mcp_tools/password_cracking/__init__.py`

Import the MCP:
`from .hashid import *`

```python
# mcp_tools/password_cracking/__init__.py
#...<SNIP>...
from .aircrack_ng import *
from .hashid import * #Tool imported
```

## Step 4 - Add to profile

Inside `mcp_core/tool_profiles.py`

Find the correct profile and add it:
``` python
"password_cracking": [
	#...<SNIP>...
	lambda mcp, client, logger: register_aircrack_ng_tools(mcp, client, logger),
	# NEW TOOL ADDED BELOW
	lambda mcp, client, logger: register_hashid_tool(mcp, client, logger)
],
```

## Step 5 - Verify it 

Fire up the MCP server and check if you can either see the tool in the list, or simply see the log for `Discovered x tools`.

If you aren't using the `--profile full` you might not see it. 
See [Flags](https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition/wiki/Flags) for more.

> This was the MCP tool part, you need to [create the endpoint](https://github.com/CommonHuman-Lab/hexstrike-ai-community-edition/wiki/Add-New-API-Endpoint) as well.
