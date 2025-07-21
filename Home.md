Welcome to the modelcontextprotocol-quickstart-resources wiki!

Model Context Protocol (MCP) – Quickstart Resources Wiki
🧩 Overview
The Model Context Protocol (MCP) is a standardized framework that enables language models (LLMs) to interact with external tools and APIs through a consistent interface. The Quickstart Resources repository provides reference implementations of MCP clients and servers in TypeScript and Python, designed for rapid prototyping, education, and integration.

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Repository Structure</p>
<p>
Component | Language | Purpose
-- | -- | --
mcp-client-typescript | TypeScript | MCP client that interfaces with LLMs
mcp-client-python | Python | Python-based MCP client
weather-server-typescript | TypeScript | Example MCP server providing weather tools
weather-server-python | Python | Python version of the weather server

Core Features
- Tool Discovery: Clients retrieve available tools from servers using listTools().
- Tool Execution: Clients send structured requests to invoke tools like get_forecast or get_alerts.
- Result Integration: Server responses are parsed and returned to the LLM for contextual use.
- Cross-Language Support: TypeScript and Python implementations allow flexible integration.

Example Use Case: Weather Query
- LLM requests weather data.
- MCP client identifies the appropriate tool (get_forecast).
- Client sends request to MCP server with location parameters.
- Server returns structured forecast data.
- LLM integrates the result into its response.


</p>
<p>Each client connects to a server via <strong>StdIO transport</strong>, enabling tool discovery, execution, and result handling.</p>
<p></p>
<p>🔧 Core Features</p>
<ul><li><strong>Tool Discovery</strong>: Clients retrieve available tools from servers using <code>listTools()</code>.</li>
<li><strong>Tool Execution</strong>: Clients send structured requests to invoke tools like <code>get_forecast</code> or <code>get_alerts</code>.</li>
<li><strong>Result Integration</strong>: Server responses are parsed and returned to the LLM for contextual use.</li>
<li><strong>Cross-Language Support</strong>: TypeScript and Python implementations allow flexible integration.</li>
</ul>
<p></p>
<p>🌐 Example Use Case: Weather Query</p>
<ol><li>LLM requests weather data.</li>
<li>MCP client identifies the appropriate tool (<code>get_forecast</code>).</li>
<li>Client sends request to MCP server with location parameters.</li>
<li>Server returns structured forecast data.</li>
<li>LLM integrates the result into its response.</li>
</ol>
<p></p>
<p>🚀 Getting Started</p>
<p>To run the examples:</p>
<p><p># Clone the repository
git clone https://github.com/modelcontextprotocol/quickstart-resources

# Navigate to a client or server directory
cd mcp-client-python

# Install dependencies
pip install -r requirements.txt

# Run the client or server
python client.py
</p>
</p>
<p>For TypeScript:</p>
<p><p>cd mcp-client-typescript
npm install
npm start
</p>
</p>
<p></p>
<p>🧠 Architecture Highlights</p>
<ul><li><strong>Transport</strong>: StdIO-based communication between client and server.</li>
<li><strong>Tool Definition</strong>: JSON Schema used to define tool inputs and outputs.</li>
<li><strong>Claude API Integration</strong>: TypeScript client includes support for Anthropic’s Claude API.</li>
<li><strong>Modular Design</strong>: Each component can be deployed independently as a microservice.</li>
</ul>
<p></p>
<p>📚 Resources & Documentation</p>
<ul><li><a href="https://deepwiki.com/modelcontextprotocol/quickstart-resources">DeepWiki Overview</a></li>
<li><a href="https://opendeep.wiki/modelcontextprotocol/quickstart-resources">OpenDeekWiki Documentation</a></li>
<li><a href="https://github.com/modelcontextprotocol/quickstart-resources">GitHub Repository</a></li>
<li><a href="https://modelcontextprotocol.info/docs/quickstart/">Official Quickstart Guide</a></li>
<li><a href="https://modelcontextprotocol.io/docs/concepts/resources">MCP Resource Concepts</a></li>
</ul>
<p></p>
<p>Would you like a visual diagram of the architecture or a walkthrough of how to build your own MCP tool?</p>
<!--EndFragment --></BODY></HTML>Repository Structure
| Component | Language | Purpose | 
| mcp-client-typescript | TypeScript | MCP client that interfaces with LLMs | 
| mcp-client-python | Python | Python-based MCP client | 
| weather-server-typescript | TypeScript | Example MCP server providing weather tools | 
| weather-server-python | Python | Python version of the weather server | 


Each client connects to a server via StdIO transport, enabling tool discovery, execution, and result handling.

🔧 Core Features
- Tool Discovery: Clients retrieve available tools from servers using listTools().
- Tool Execution: Clients send structured requests to invoke tools like get_forecast or get_alerts.
- Result Integration: Server responses are parsed and returned to the LLM for contextual use.
- Cross-Language Support: TypeScript and Python implementations allow flexible integration.

🌐 Example Use Case: Weather Query
- LLM requests weather data.
- MCP client identifies the appropriate tool (get_forecast).
- Client sends request to MCP server with location parameters.
- Server returns structured forecast data.
- LLM integrates the result into its response.

🚀 Getting Started
To run the examples:
# Clone the repository
git clone https://github.com/modelcontextprotocol/quickstart-resources

# Navigate to a client or server directory
cd mcp-client-python

# Install dependencies
pip install -r requirements.txt

# Run the client or server
python client.py


For TypeScript:
cd mcp-client-typescript
npm install
npm start

BASH

# Clone the repository
git clone https://github.com/modelcontextprotocol/quickstart-resources

# Navigate to a client or server directory
cd mcp-client-python

# Install dependencies
pip install -r requirements.txt

# Run the client or server
python client.py

BASH
cd mcp-client-typescript
npm install
npm start


🧠 Architecture Highlights
- Transport: StdIO-based communication between client and server.
- Tool Definition: JSON Schema used to define tool inputs and outputs.
- Claude API Integration: TypeScript client includes support for Anthropic’s Claude API.
- Modular Design: Each component can be deployed independently as a microservice.

📚 Resources & Documentation
- [DeepWiki Overview](https://deepwiki.com/modelcontextprotocol/quickstart-resources)
- [OpenDeekWiki Documentation](https://opendeep.wiki/modelcontextprotocol/quickstart-resources)
- [GitHub Repository](https://github.com/modelcontextprotocol/quickstart-resources)
- [Official Quickstart Guide](https://modelcontextprotocol.info/docs/quickstart/)
- [MCP Resource Concepts](https://modelcontextprotocol.io/docs/concepts/resources)

Architecture Diagram: MCP Quickstart Resources
+------------------------+       StdIO        +-------------------------+
|                        | <----------------> |                         |
|   MCP Client (Python)  |                   | MCP Server (Weather API) |
|   or (TypeScript)      |                   |   or Any Custom Tool     |
|                        | <----------------> |                         |
+------------------------+                   +-------------------------+
         |                                                ▲
         ▼                                                |
+------------------------+       Tool Response            |
|  Claude API / LLM      | <------------------------------+
+------------------------+



🚀 Flow Overview
- Client Initialization: The MCP client (Python or TypeScript) launches and connects to a server via StdIO.
- Tool Discovery: It queries the server with listTools() to get available functions like get_forecast.
- Tool Execution: When the LLM (e.g., Claude API) wants to use a tool, the client sends a request to the server with structured inputs.
- Tool Response: The server processes the request (e.g., fetches weather data) and returns a structured response.
- LLM Integration: The result is passed to the LLM, which integrates it into its natural-language output.

🛠️ Build Your Own Tool with MCP
Want to create your own MCP-compatible tool? Here’s a quick roadmap:
1. Define the Tool
- Use JSON Schema to describe the input/output.
{
  "name": "get_city_weather",
  "description": "Returns the weather for a city",
  "parameters": {
    "type": "object",
    "properties": {
      "city": { "type": "string" }
    },
    "required": ["city"]
  }
}


2. Create the Server
- In Python, create a tool handler and set up StdIO transport:
def get_city_weather(city):
    return { "forecast": f"It's sunny in {city}!" }


3. Register the Tool
- Provide a registry of available tools when the client calls listTools().
4. Hook It Up to an MCP Client
- Test locally using the quickstart resources: run the server, connect with the client, trigger from an LLM.

Demo Scenario: Weather Server Responding to Different Cities
Let’s say you’ve set up an MCP weather server using the [Open-Meteo API](https://lobehub.com/mcp/raulcalderon-my-first-mcp). Here's how it would respond to various cities:

json
[
  {
    "city": "Tokyo",
    "temperature": "28°C",
    "condition": "Partly Cloudy",
    "humidity": "65%",
    "wind": "12 km/h"
  },
  {
    "city": "Paris",
    "temperature": "22°C",
    "condition": "Rain Showers",
    "humidity": "78%",
    "wind": "8 km/h"
  },
  {
    "city": "Nairobi",
    "temperature": "25°C",
    "condition": "Sunny",
    "humidity": "55%",
    "wind": "10 km/h"
  }
]

“Today in Tokyo it’s partly cloudy with a high of 28°C. Paris is experiencing rain showers at 22°C, while Nairobi enjoys sunny skies at 25°C.”

Template: Create Your Own MCP Tool from Scratch (Python)
Here’s a minimal Python MCP server using fastmcp:
📁 File: weather_server.py
from fastmcp import FastMCP

mcp = FastMCP("weather-server")

@mcp.tool
def get_weather_by_city(city: str) -> dict:
    """Returns current weather for a given city."""
    # Simulated response (replace with real API call)
    return {
        "city": city,
        "temperature": "26°C",
        "condition": "Sunny",
        "humidity": "60%",
        "wind": "15 km/h"
    }

if __name__ == "__main__":
    mcp.run()


🧪 Test It Locally
python weather_server.py


Then connect your MCP client (like Claude or Copilot) via StdIO and invoke get_weather_by_city.

🧠 Bonus Tip: Add Multiple Tools
You can expand your server with tools like:
- get_forecast(city: str, days: int)
- compare_temperatures(cities: List[str])
- get_alerts(city: str)
Want help building one of these tools or integrating a real API like OpenWeatherMap or Japan Meteorological Agency? I’ve got you covered. Let’s build something brilliant. ⚡

python
from fastmcp import FastMCP

mcp = FastMCP("weather-server")

@mcp.tool
def get_weather_by_city(city: str) -> dict:
    """Returns current weather for a given city."""
    # Simulated response (replace with real API call)
    return {
        "city": city,
        "temperature": "26°C",
        "condition": "Sunny",
        "humidity": "60%",
        "wind": "15 km/h"
    }

if __name__ == "__main__":
    mcp.run()


Test It Locally
python weather_server.py


Then connect your MCP client (like Claude or Copilot) via StdIO and invoke get_weather_by_city.

🧠 Bonus Tip: Add Multiple Tools
You can expand your server with tools like:
- get_forecast(city: str, days: int)
- compare_temperatures(cities: List[str])
- get_alerts(city: str)




