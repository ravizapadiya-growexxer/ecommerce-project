# MCP Mastery: A 10-Week Practical Learning Roadmap

> **Philosophy:** Build first, understand deeper later. Every concept is introduced only when you need it to write working code.

---

## Table of Contents

1. [Overview & What You'll Build](#overview)
2. [Prerequisites & Environment Setup](#setup)
3. [Phase 1 — Foundation (Weeks 1–2)](#phase-1)
4. [Phase 2 — Core Skills (Weeks 3–4)](#phase-2)
5. [Phase 3 — Integration (Weeks 5–6)](#phase-3)
6. [Phase 4 — Advanced Implementation (Weeks 7–8)](#phase-4)
7. [Phase 5 — Specialization (Weeks 9–10)](#phase-5)
8. [Complete Projects Reference](#projects)
9. [Troubleshooting Guide](#troubleshooting)
10. [Resources](#resources)

---

## Overview & What You'll Build {#overview}

**Model Context Protocol (MCP)** is an open standard (created by Anthropic) that lets AI assistants like Claude connect to external data sources, tools, and services through a standardized interface.

**Think of it this way:**
- Without MCP → Claude can only use its training data
- With MCP → Claude can read your files, query your database, call APIs, run code, and do almost anything a program can do

---

> ### 📖 Concept: How MCP Actually Works (The Big Picture)
>
> Think of MCP like a **USB standard for AI tools**. Without a USB standard, every device would need a custom cable — chaos. Without MCP, every AI tool would need custom integration code — also chaos. MCP is the standard "plug" that makes any tool work with any AI.
>
> There are **3 actors** in every MCP interaction:
>
> ```
> ┌─────────────────────────────────────────────────────────┐
> │  HOST (Claude Desktop / VS Code / your app)             │
> │  — the AI-powered application the user talks to          │
> │                                                          │
> │       ┌──────────────┐     ┌──────────────┐            │
> │       │  MCP Client  │     │  MCP Client  │            │
> │       │  (built-in)  │     │  (built-in)  │            │
> │       └──────┬───────┘     └──────┬───────┘            │
> └──────────────┼───────────────────┼─────────────────────┘
>                │ stdio/SSE          │ stdio/SSE
>                ▼                   ▼
>       ┌────────────────┐  ┌────────────────┐
>       │   MCP Server   │  │   MCP Server   │
>       │  (your code)   │  │  (your code)   │
>       │                │  │                │
>       │  Tools         │  │  Tools         │
>       │  Resources     │  │  Resources     │
>       │  Prompts       │  │  Prompts       │
>       └───────┬────────┘  └───────┬────────┘
>               │                   │
>         ┌─────▼──────┐    ┌──────▼──────┐
>         │ Database   │    │  Weather API │
>         │ File System│    │  Git Repo    │
>         └────────────┘    └─────────────┘
> ```
>
> - **Host** = The application running Claude (Claude Desktop, VS Code, etc.) — you don't build this
> - **MCP Client** = Built into the host, handles the protocol communication — you don't build this either
> - **MCP Server** = **What you build** — your code that exposes tools/resources/prompts
>
> The host asks Claude *"what tools are available?"*, Claude asks your server, your server answers. When a user says *"check the weather"*, Claude calls your weather tool, gets the result, and uses it in its response. You only write the server.

---

**What you'll build across 10 weeks:**

| Week | Project | What It Does |
|------|---------|--------------|
| 1–2 | Hello World Server | Your first working MCP server |
| 3–4 | Weather Data Server | Resource server pulling live weather data |
| 4 | File Manager Server | Tool server for file operations |
| 5–6 | Git Integration Server | Real git operations via Claude |
| 7–8 | Database Query Server | SQLite server with state management |
| 9–10 | Claude Chat Enhancement | Full production integration |

---

## Prerequisites & Environment Setup {#setup}

### What You Need Before Starting

```bash
# Verify these are installed
node --version     # Need v18.0.0 or higher
npm --version      # Need v8.0.0 or higher
git --version      # Any recent version
code --version     # VS Code (optional but recommended)
```

### Install Node.js (if needed)

```bash
# Using nvm (recommended — lets you switch Node versions)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc   # or ~/.zshrc on Mac

nvm install 20
nvm use 20
nvm alias default 20

# Verify
node --version     # Should show v20.x.x
```

### Install Global Tools

```bash
npm install -g typescript ts-node nodemon
npm install -g @anthropic-ai/claude-desktop-config  # Optional helper

# Verify TypeScript
tsc --version      # Should show Version 5.x.x
```

### Create Your Workspace

```bash
mkdir ~/mcp-learning
cd ~/mcp-learning
mkdir -p projects/{01-hello-world,02-weather-server,03-file-manager,04-git-server,05-database-server,06-chat-enhancement}
```

### Install Claude Desktop (for testing)

Download from: https://claude.ai/download

After installing, find the config file:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

---

## Phase 1 — Foundation (Weeks 1–2) {#phase-1}

### What You'll Be Able to Do After Phase 1
- Explain what MCP is without reading notes
- Set up a TypeScript MCP project from scratch
- Build and run a working MCP server
- Connect your server to Claude Desktop
- Test your server manually

---

### Week 1: Your First MCP Server

#### The Only Theory You Need Right Now

> ### 📖 Concept: stdio — How Your Server Talks to Claude
>
> **stdio** stands for *standard input/output* — the simplest communication channel a process can have. Every program you run in a terminal has three standard streams: **stdin** (keyboard input), **stdout** (screen output), and **stderr** (error output).
>
> Your MCP server uses these streams as a communication pipe:
>
> ```
> Claude Desktop                     Your MCP Server (node dist/index.js)
>       │                                         │
>       │  ──── JSON message via stdin ────►      │
>       │                                         │  (your code runs)
>       │  ◄─── JSON response via stdout ────     │
>       │                                         │
> ```
>
> **Why stdio?** Because it works everywhere — no ports, no networking, no firewall rules. Claude Desktop just spawns your Node.js process and talks to it through its own stdin/stdout. That's why you always run your server with `node dist/index.js`, not as a web server.
>
> **Why `console.error` instead of `console.log` for debugging?**
> Because `console.log` writes to stdout — the same channel Claude uses to read your responses. Writing debug text there would corrupt the JSON stream and break everything. `console.error` writes to stderr, which Claude ignores.

> ### 📖 Concept: JSON-RPC — The Message Format
>
> All messages between Claude and your server follow the **JSON-RPC 2.0** format. Think of it as a simple envelope structure:
>
> **A request Claude sends to your server looks like:**
> ```json
> {
>   "jsonrpc": "2.0",
>   "id": 1,
>   "method": "tools/call",
>   "params": { "name": "greet", "arguments": { "name": "Ravi" } }
> }
> ```
>
> **Your server responds with:**
> ```json
> {
>   "jsonrpc": "2.0",
>   "id": 1,
>   "result": { "content": [{ "type": "text", "text": "Hello, Ravi!" }] }
> }
> ```
>
> The `id` field matches the request to the response (like a ticket number). The MCP SDK handles all this formatting automatically — you just return plain objects from your handlers and the SDK wraps them in the correct envelope.

> ### 📖 Concept: The 3 MCP Primitives
>
> Everything an MCP server exposes falls into exactly one of three categories:
>
> | Primitive | Analogy | Claude's Behavior | When to Use |
> |-----------|---------|-------------------|-------------|
> | **Tool** | A function you call | Claude *calls* it with arguments, waits for result | Performing actions — write file, send email, run query |
> | **Resource** | A URL/file to read | Claude *reads* it like a document | Exposing data — current status, file contents, API feed |
> | **Prompt** | A reusable template | Claude *fills it in* and uses as its instructions | Repeatable workflows — code review, data analysis |
>
> **Decision rule:** If it *changes something or does something* → Tool. If it *returns data to read* → Resource. If it *provides instruction templates* → Prompt.

MCP servers communicate over **stdio** (standard input/output). Claude sends JSON messages in, your server sends JSON messages out. The MCP SDK handles all that plumbing — you just write the logic.

Three things an MCP server can expose:
- **Resources** — Data Claude can read (like files, database rows, API responses)
- **Tools** — Functions Claude can call (like "send email", "create file", "query database")
- **Prompts** — Reusable prompt templates with parameters

---

### Project 1: Hello World MCP Server

**Goal:** A running MCP server with one tool, connected to Claude Desktop.

#### Step 1: Initialize the Project

```bash
cd ~/mcp-learning/projects/01-hello-world
npm init -y
```

#### Step 2: Install Dependencies

```bash
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node tsx
```

#### Step 3: Configure TypeScript

> ### 📖 Concept: TypeScript + ESM (Why the Setup Is This Way)
>
> **TypeScript** is JavaScript with type annotations. You write `.ts` files, run `tsc` (TypeScript compiler), and it outputs plain `.js` files that Node.js can run. The `dist/` folder contains that compiled output.
>
> **ESM (ES Modules)** is the modern JavaScript module system. You'll see `"type": "module"` in `package.json` and imports like `import { foo } from "./foo.js"`. The `.js` extension in imports is required even though the source file is `.ts` — this trips up almost everyone at first.
>
> **Why these two specific tsconfig settings?**
> - `"module": "Node16"` → tells TypeScript to output modern ESM-compatible code
> - `"moduleResolution": "Node16"` → tells TypeScript how to find imported files (same rules Node.js uses)
>
> **The build workflow you'll use every time:**
> ```
> src/index.ts  ──(tsc)──►  dist/index.js  ──(node)──►  running server
>   your code                 compiled output             Claude talks to this
> ```

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

Update `package.json`:

```json
{
  "name": "hello-world-mcp",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx src/index.ts"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "tsx": "^4.0.0",
    "typescript": "^5.0.0"
  }
}
```

#### Step 4: Write the Server

> ### 📖 Concept: Zod — Why We Validate Inputs
>
> **Zod** is a schema validation library. When Claude calls your tool, it sends arguments as a JSON object. Without validation, you'd have to manually check if every field exists and has the right type — tedious and error-prone.
>
> Zod lets you declare what you expect and automatically:
> - Rejects calls with wrong types (e.g., a number where you expected a string)
> - Applies default values for optional parameters
> - Generates documentation for Claude so it knows what arguments to send
>
> ```typescript
> // Without Zod — manual, fragile:
> if (!args.name || typeof args.name !== 'string') throw new Error("name required");
>
> // With Zod — declarative, safe:
> { name: z.string(), age: z.number().min(0).default(0) }
> ```
>
> The Zod schema also serves double duty: the MCP SDK reads it to tell Claude *"this tool accepts a required string called name and an optional number called age"*. Claude uses this to fill in arguments correctly.

Create `src/index.ts`:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

// Create the server instance
const server = new McpServer({
  name: "hello-world",
  version: "1.0.0",
});

// Tool 1: Simple greeting
server.tool(
  "greet",
  "Returns a personalized greeting message",
  {
    name: z.string().describe("The name of the person to greet"),
    language: z
      .enum(["english", "spanish", "french", "japanese"])
      .default("english")
      .describe("Language for the greeting"),
  },
  async ({ name, language }) => {
    const greetings: Record<string, string> = {
      english: `Hello, ${name}! Welcome to MCP.`,
      spanish: `¡Hola, ${name}! Bienvenido a MCP.`,
      french: `Bonjour, ${name}! Bienvenue à MCP.`,
      japanese: `こんにちは、${name}! MCPへようこそ。`,
    };

    return {
      content: [
        {
          type: "text",
          text: greetings[language],
        },
      ],
    };
  }
);

// Tool 2: Echo with timestamp
server.tool(
  "echo",
  "Echoes back the input with a timestamp",
  {
    message: z.string().describe("Message to echo back"),
  },
  async ({ message }) => {
    const timestamp = new Date().toISOString();
    return {
      content: [
        {
          type: "text",
          text: `[${timestamp}] Echo: ${message}`,
        },
      ],
    };
  }
);

// Tool 3: Simple calculator
server.tool(
  "calculate",
  "Performs basic arithmetic operations",
  {
    a: z.number().describe("First number"),
    b: z.number().describe("Second number"),
    operation: z
      .enum(["add", "subtract", "multiply", "divide"])
      .describe("The operation to perform"),
  },
  async ({ a, b, operation }) => {
    let result: number;
    let expression: string;

    switch (operation) {
      case "add":
        result = a + b;
        expression = `${a} + ${b} = ${result}`;
        break;
      case "subtract":
        result = a - b;
        expression = `${a} - ${b} = ${result}`;
        break;
      case "multiply":
        result = a * b;
        expression = `${a} × ${b} = ${result}`;
        break;
      case "divide":
        if (b === 0) {
          return {
            content: [{ type: "text", text: "Error: Cannot divide by zero" }],
            isError: true,
          };
        }
        result = a / b;
        expression = `${a} ÷ ${b} = ${result}`;
        break;
    }

    return {
      content: [
        {
          type: "text",
          text: expression!,
        },
      ],
    };
  }
);

// Start the server using stdio transport
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  // Note: console.error goes to stderr (visible for debugging), not stdout (which MCP uses)
  console.error("Hello World MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

#### Step 5: Build and Test

```bash
# Build
npm run build

# Quick smoke test — run the server and verify it starts
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | node dist/index.js
```

**Expected output** (you'll see JSON response on stdout):
```json
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":"hello-world","version":"1.0.0"}}}
```

#### Step 6: Connect to Claude Desktop

Open your Claude Desktop config file and add your server:

```json
{
  "mcpServers": {
    "hello-world": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/01-hello-world/dist/index.js"]
    }
  }
}
```

> Replace `/home/YOUR_USERNAME` with your actual home path (run `echo $HOME` to find it).

Restart Claude Desktop. You should see a hammer icon (🔨) indicating tools are available.

**Test it:** Ask Claude: *"Use the greet tool to greet me in Spanish"*

#### Verification Checklist
- [ ] `npm run build` completes without errors
- [ ] Direct JSON test returns a valid response
- [ ] Claude Desktop shows the hammer icon
- [ ] Claude can successfully call `greet`, `echo`, and `calculate`

---

### Week 2: Adding Resources and Understanding the Protocol

#### Add Resources to Your Hello World Server

> ### 📖 Concept: Resources vs Tools — When to Use Each
>
> This is the most common source of confusion for beginners. Here's the practical rule:
>
> **Use a Resource when:**
> - The data already exists somewhere and you're just exposing it
> - Claude needs to *read* it before doing something else
> - The same data might be read multiple times
> - Examples: current server status, a config file, today's news feed, a user's profile
>
> **Use a Tool when:**
> - Something needs to *happen* as a result of calling it
> - It has side effects (writes to disk, calls an API, sends a message)
> - The result depends on arguments Claude provides
> - Examples: create a file, send an email, run a query, fetch weather for a specific city
>
> **Concrete example — weather:**
> - `weather://london` → **Resource** (London's weather is a piece of data you expose)
> - `get-forecast(city, days)` → **Tool** (fetches forecast for any city Claude specifies)
>
> Both can make HTTP calls internally. The difference is *intent*: resources are "look up this thing", tools are "do this thing".

Resources are data endpoints — Claude reads them, it doesn't call them like functions.

Add to `src/index.ts` before the `main()` call:

> ### 📖 Concept: URI Templates — Dynamic Resource Addresses
>
> A **URI** (Uniform Resource Identifier) is just an address for a piece of data — like a URL but not limited to HTTP. In MCP, resources have URIs like `weather://london` or `db://mydb/schema`.
>
> A **URI Template** is an address with placeholders, like a URL pattern with variables in curly braces:
>
> ```
> weather://{city}      →   matches  weather://london
>                           matches  weather://tokyo
>                           matches  weather://paris
>
> db://{name}/schema    →   matches  db://users/schema
>                           matches  db://products/schema
> ```
>
> Without URI templates, you'd need to register a separate resource for every possible city. With templates, one registration handles them all — the `{city}` part is extracted and passed to your handler as a parameter.
>
> **Think of it like Express.js routes:** `/users/:id` matches `/users/42` and gives you `id = "42"`. URI templates do the same for MCP resources.

```typescript
import { ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";

// Static resource — always the same content
server.resource(
  "info://server",
  "Information about this MCP server",
  async (uri) => ({
    contents: [
      {
        uri: uri.href,
        mimeType: "application/json",
        text: JSON.stringify(
          {
            name: "hello-world",
            version: "1.0.0",
            tools: ["greet", "echo", "calculate"],
            author: "Your Name",
            description: "A learning MCP server",
          },
          null,
          2
        ),
      },
    ],
  })
);

// Dynamic resource with URI template
server.resource(
  new ResourceTemplate("counter://{start}/{end}", { list: undefined }),
  "Generates a number sequence",
  async (uri, { start, end }) => {
    const from = parseInt(start as string, 10);
    const to = parseInt(end as string, 10);

    if (isNaN(from) || isNaN(to)) {
      throw new Error("start and end must be valid integers");
    }

    if (to - from > 100) {
      throw new Error("Range too large — maximum 100 numbers");
    }

    const numbers = Array.from({ length: to - from + 1 }, (_, i) => from + i);

    return {
      contents: [
        {
          uri: uri.href,
          mimeType: "text/plain",
          text: numbers.join(", "),
        },
      ],
    };
  }
);
```

#### Add a Prompt Template

```typescript
// Prompt templates give Claude reusable instructions
server.prompt(
  "code-review",
  "Generates a structured code review request",
  {
    language: z.string().describe("Programming language"),
    focus: z
      .enum(["security", "performance", "readability", "all"])
      .default("all")
      .describe("What to focus the review on"),
  },
  ({ language, focus }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Please review the following ${language} code with a focus on ${focus}. 
          
For each issue found:
1. Identify the specific line or section
2. Explain why it's a problem  
3. Provide a concrete fix

Paste the code after this message.`,
        },
      },
    ],
  })
);
```

#### Understanding What Just Happened — The Full Message Flow

> ### 📖 Concept: What the JSON-RPC Messages Actually Mean
>
> When you ran the smoke test earlier, you sent this raw message:
> ```json
> {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05",...}}
> ```
>
> Here's what each part does:
>
> | Message | What It Does | Claude Sends This When... |
> |---------|-------------|--------------------------|
> | `initialize` | Handshake — client and server agree on protocol version and capabilities | Claude Desktop starts up and connects to your server |
> | `tools/list` | "Tell me all your tools and their schemas" | Claude wants to know what actions are available |
> | `resources/list` | "Tell me all your resources" | Claude wants to know what data is available |
> | `tools/call` | "Run this tool with these arguments" | Claude decides to call a specific tool |
> | `resources/read` | "Give me the content at this URI" | Claude wants to read a resource |
>
> The MCP SDK handles `initialize`, `tools/list`, and `resources/list` for you automatically — you just register your tools and resources. You only write the *logic* inside each handler.

Run the list tools command to see what your server advertises:

```bash
# List all tools your server exposes
node -e "
const { spawn } = require('child_process');
const server = spawn('node', ['dist/index.js']);

const initMsg = JSON.stringify({jsonrpc:'2.0',id:1,method:'initialize',params:{protocolVersion:'2024-11-05',capabilities:{},clientInfo:{name:'test',version:'1.0'}}}) + '\n';
const listMsg = JSON.stringify({jsonrpc:'2.0',id:2,method:'tools/list',params:{}}) + '\n';

server.stdout.on('data', (d) => console.log(d.toString()));
server.stdin.write(initMsg);
setTimeout(() => server.stdin.write(listMsg), 100);
setTimeout(() => server.kill(), 500);
"
```

---

### Phase 1 Milestones

By the end of Week 2, you should have:
- [ ] A working TypeScript MCP server project structure
- [ ] Server with 3 tools, 2 resources, 1 prompt
- [ ] Claude Desktop connection working
- [ ] Understanding of stdio transport
- [ ] Ability to manually send JSON-RPC messages for testing

---

## Phase 2 — Core Skills (Weeks 3–4) {#phase-2}

### What You'll Be Able to Do After Phase 2
- Build resource servers that fetch live data
- Build tool servers that perform real actions
- Handle errors gracefully without crashing
- Validate input thoroughly
- Structure server code for maintainability

---

### Project 2: Weather Data Server (Resource-Focused)

**Goal:** A resource server that fetches real weather data using the Open-Meteo API (free, no API key required).

#### Step 1: Initialize

```bash
cd ~/mcp-learning/projects/02-weather-server
npm init -y
npm install @modelcontextprotocol/sdk zod node-fetch
npm install -D typescript @types/node tsx
```

Copy the `tsconfig.json` and `package.json` from Project 1 (update the name to `weather-mcp`).

#### Step 2: Create Type Definitions

Create `src/types.ts`:

```typescript
export interface Coordinates {
  latitude: number;
  longitude: number;
  city: string;
  country: string;
}

export interface CurrentWeather {
  temperature: number;
  windspeed: number;
  weathercode: number;
  time: string;
}

export interface WeatherForecast {
  daily: {
    time: string[];
    temperature_2m_max: number[];
    temperature_2m_min: number[];
    precipitation_sum: number[];
    weathercode: number[];
  };
}

export interface WeatherData {
  city: string;
  country: string;
  latitude: number;
  longitude: number;
  current: CurrentWeather;
  forecast: WeatherForecast;
}
```

#### Step 3: Create Weather Service

Create `src/weather-service.ts`:

```typescript
import { Coordinates, WeatherData } from "./types.js";

// WMO weather interpretation codes
const WEATHER_CODES: Record<number, string> = {
  0: "Clear sky",
  1: "Mainly clear",
  2: "Partly cloudy",
  3: "Overcast",
  45: "Foggy",
  48: "Depositing rime fog",
  51: "Light drizzle",
  53: "Moderate drizzle",
  55: "Dense drizzle",
  61: "Slight rain",
  63: "Moderate rain",
  65: "Heavy rain",
  71: "Slight snow",
  73: "Moderate snow",
  75: "Heavy snow",
  77: "Snow grains",
  80: "Slight rain showers",
  81: "Moderate rain showers",
  82: "Violent rain showers",
  85: "Slight snow showers",
  86: "Heavy snow showers",
  95: "Thunderstorm",
  96: "Thunderstorm with slight hail",
  99: "Thunderstorm with heavy hail",
};

// City coordinates database (expand as needed)
const CITY_COORDINATES: Record<string, Coordinates> = {
  london: { latitude: 51.5074, longitude: -0.1278, city: "London", country: "UK" },
  "new york": { latitude: 40.7128, longitude: -74.006, city: "New York", country: "USA" },
  tokyo: { latitude: 35.6762, longitude: 139.6503, city: "Tokyo", country: "Japan" },
  paris: { latitude: 48.8566, longitude: 2.3522, city: "Paris", country: "France" },
  sydney: { latitude: -33.8688, longitude: 151.2093, city: "Sydney", country: "Australia" },
  berlin: { latitude: 52.52, longitude: 13.405, city: "Berlin", country: "Germany" },
  toronto: { latitude: 43.6532, longitude: -79.3832, city: "Toronto", country: "Canada" },
  dubai: { latitude: 25.2048, longitude: 55.2708, city: "Dubai", country: "UAE" },
  mumbai: { latitude: 19.076, longitude: 72.8777, city: "Mumbai", country: "India" },
  singapore: { latitude: 1.3521, longitude: 103.8198, city: "Singapore", country: "Singapore" },
};

export function getWeatherDescription(code: number): string {
  return WEATHER_CODES[code] ?? "Unknown conditions";
}

export function getCityCoordinates(cityName: string): Coordinates | null {
  return CITY_COORDINATES[cityName.toLowerCase()] ?? null;
}

export function listAvailableCities(): string[] {
  return Object.values(CITY_COORDINATES).map((c) => `${c.city}, ${c.country}`);
}

export async function fetchWeatherData(coords: Coordinates): Promise<WeatherData> {
  const { latitude, longitude } = coords;

  const url = new URL("https://api.open-meteo.com/v1/forecast");
  url.searchParams.set("latitude", String(latitude));
  url.searchParams.set("longitude", String(longitude));
  url.searchParams.set("current_weather", "true");
  url.searchParams.set(
    "daily",
    "temperature_2m_max,temperature_2m_min,precipitation_sum,weathercode"
  );
  url.searchParams.set("timezone", "auto");
  url.searchParams.set("forecast_days", "7");

  const response = await fetch(url.toString());

  if (!response.ok) {
    throw new Error(`Weather API error: ${response.status} ${response.statusText}`);
  }

  const data = (await response.json()) as {
    current_weather: {
      temperature: number;
      windspeed: number;
      weathercode: number;
      time: string;
    };
    daily: {
      time: string[];
      temperature_2m_max: number[];
      temperature_2m_min: number[];
      precipitation_sum: number[];
      weathercode: number[];
    };
  };

  return {
    city: coords.city,
    country: coords.country,
    latitude,
    longitude,
    current: data.current_weather,
    forecast: { daily: data.daily },
  };
}

export function formatWeatherReport(data: WeatherData): string {
  const current = data.current;
  const lines: string[] = [
    `Weather Report: ${data.city}, ${data.country}`,
    `${"=".repeat(40)}`,
    `Current Conditions (as of ${current.time}):`,
    `  Temperature: ${current.temperature}°C`,
    `  Wind Speed: ${current.windspeed} km/h`,
    `  Conditions: ${getWeatherDescription(current.weathercode)}`,
    ``,
    `7-Day Forecast:`,
    `${"─".repeat(40)}`,
  ];

  for (let i = 0; i < data.forecast.daily.time.length; i++) {
    const date = new Date(data.forecast.daily.time[i]).toLocaleDateString("en-US", {
      weekday: "short",
      month: "short",
      day: "numeric",
    });
    lines.push(
      `${date.padEnd(12)} ${String(data.forecast.daily.temperature_2m_min[i]).padStart(3)}°C – ` +
        `${String(data.forecast.daily.temperature_2m_max[i]).padStart(3)}°C | ` +
        `${getWeatherDescription(data.forecast.daily.weathercode[i])} | ` +
        `Rain: ${data.forecast.daily.precipitation_sum[i]}mm`
    );
  }

  return lines.join("\n");
}
```

#### Step 4: Main Server

Create `src/index.ts`:

```typescript
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import {
  fetchWeatherData,
  getCityCoordinates,
  formatWeatherReport,
  listAvailableCities,
  getWeatherDescription,
} from "./weather-service.js";

const server = new McpServer({
  name: "weather-server",
  version: "1.0.0",
});

// ─── RESOURCES ─────────────────────────────────────────────────────────────

// Static resource: list all supported cities
server.resource("weather://cities", "List of all supported cities", async (uri) => ({
  contents: [
    {
      uri: uri.href,
      mimeType: "application/json",
      text: JSON.stringify({ cities: listAvailableCities() }, null, 2),
    },
  ],
}));

// Dynamic resource: weather for a specific city
server.resource(
  new ResourceTemplate("weather://{city}", { list: undefined }),
  "Current weather and 7-day forecast for a city",
  async (uri, { city }) => {
    const coords = getCityCoordinates(city as string);

    if (!coords) {
      throw new Error(
        `City "${city}" not found. Available cities: ${listAvailableCities().join(", ")}`
      );
    }

    const weather = await fetchWeatherData(coords);
    const report = formatWeatherReport(weather);

    return {
      contents: [
        {
          uri: uri.href,
          mimeType: "text/plain",
          text: report,
        },
      ],
    };
  }
);

// ─── TOOLS ──────────────────────────────────────────────────────────────────

// Tool: Get current weather (simpler than the full resource)
server.tool(
  "get-current-weather",
  "Get the current weather conditions for a city",
  {
    city: z.string().describe("City name (e.g., London, Tokyo, Paris)"),
  },
  async ({ city }) => {
    const coords = getCityCoordinates(city);

    if (!coords) {
      return {
        content: [
          {
            type: "text",
            text: `City "${city}" not found. Available cities:\n${listAvailableCities().join("\n")}`,
          },
        ],
        isError: true,
      };
    }

    try {
      const weather = await fetchWeatherData(coords);
      const current = weather.current;

      return {
        content: [
          {
            type: "text",
            text:
              `Current weather in ${coords.city}, ${coords.country}:\n` +
              `Temperature: ${current.temperature}°C\n` +
              `Conditions: ${getWeatherDescription(current.weathercode)}\n` +
              `Wind: ${current.windspeed} km/h`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Failed to fetch weather: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

// Tool: Compare weather between two cities
server.tool(
  "compare-weather",
  "Compare weather conditions between two cities",
  {
    city1: z.string().describe("First city"),
    city2: z.string().describe("Second city"),
  },
  async ({ city1, city2 }) => {
    const coords1 = getCityCoordinates(city1);
    const coords2 = getCityCoordinates(city2);

    const errors: string[] = [];
    if (!coords1) errors.push(`"${city1}" not found`);
    if (!coords2) errors.push(`"${city2}" not found`);

    if (errors.length > 0) {
      return {
        content: [{ type: "text", text: `Cities not found: ${errors.join(", ")}` }],
        isError: true,
      };
    }

    const [weather1, weather2] = await Promise.all([
      fetchWeatherData(coords1!),
      fetchWeatherData(coords2!),
    ]);

    const tempDiff = (weather1.current.temperature - weather2.current.temperature).toFixed(1);
    const warmer = weather1.current.temperature > weather2.current.temperature ? city1 : city2;

    return {
      content: [
        {
          type: "text",
          text:
            `Weather Comparison:\n\n` +
            `${weather1.city}: ${weather1.current.temperature}°C — ${getWeatherDescription(weather1.current.weathercode)}\n` +
            `${weather2.city}: ${weather2.current.temperature}°C — ${getWeatherDescription(weather2.current.weathercode)}\n\n` +
            `${warmer} is warmer by ${Math.abs(Number(tempDiff))}°C`,
        },
      ],
    };
  }
);

// ─── PROMPTS ────────────────────────────────────────────────────────────────

server.prompt(
  "travel-weather-advice",
  "Get AI-powered travel advice based on current weather",
  {
    city: z.string(),
    activity: z.enum(["hiking", "sightseeing", "beach", "business", "general"]),
  },
  ({ city, activity }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `I'm planning a ${activity} trip to ${city}. Based on the current weather data for ${city} (which you can access via the weather resource), please:
1. Summarize the current weather conditions
2. Advise whether conditions are suitable for ${activity}
3. Recommend what to pack or prepare for
4. Note any weather-related concerns for the week ahead`,
        },
      },
    ],
  })
);

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Weather MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

#### Step 5: Build & Test

```bash
npm run build

# Test: list cities
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get-current-weather","arguments":{"city":"london"}}}' | node dist/index.js
```

**Expected output:**
```
Current weather in London, UK:
Temperature: 14.2°C
Conditions: Partly cloudy
Wind: 18.3 km/h
```

Add to Claude Desktop config:
```json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/02-weather-server/dist/index.js"]
    }
  }
}
```

**Test with Claude:** *"What's the weather like in Tokyo this week? Is it good for hiking?"*

---

### Project 3: File Manager Server (Tool-Focused)

> ### 📖 Concept: Path Traversal — Why We Sandbox File Operations
>
> **Path traversal** is a security attack where a user provides a path like `../../etc/passwd` to escape the intended directory and read sensitive system files.
>
> Example of the attack:
> ```
> Intended safe directory:  /home/user/mcp-workspace/
>
> Attacker input:           "../../etc/passwd"
> Resolved path:            /home/user/mcp-workspace/../../etc/passwd
>                         = /etc/passwd   ← OUTSIDE the safe directory!
> ```
>
> Our defense: `path.resolve()` converts the path to absolute, then we check that it still *starts with* our safe root. If not, we throw an error before touching the filesystem.
>
> ```typescript
> const resolved = path.resolve(SAFE_ROOT, userInput);
> if (!resolved.startsWith(SAFE_ROOT)) {
>   throw new Error("Access denied");  // Path tried to escape the sandbox
> }
> ```
>
> This is not theoretical — it's the first thing security reviewers check for in any file-handling code. Always sandbox file access in MCP servers.

**Goal:** A tool server that safely performs file system operations with built-in path sandboxing.

```bash
cd ~/mcp-learning/projects/03-file-manager
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node tsx
```

Create `src/index.ts`:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import * as fs from "fs/promises";
import * as path from "path";
import * as os from "os";

const server = new McpServer({
  name: "file-manager",
  version: "1.0.0",
});

// Restrict operations to a safe directory (sandbox)
const SAFE_ROOT = path.join(os.homedir(), "mcp-workspace");

// Ensure safe root exists
await fs.mkdir(SAFE_ROOT, { recursive: true });

// Security: Prevent path traversal attacks
function resolveSafePath(relativePath: string): string {
  const resolved = path.resolve(SAFE_ROOT, relativePath.replace(/^\//, ""));
  if (!resolved.startsWith(SAFE_ROOT)) {
    throw new Error(`Access denied: path "${relativePath}" is outside the workspace`);
  }
  return resolved;
}

function formatFileSize(bytes: number): string {
  if (bytes < 1024) return `${bytes} B`;
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
  return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
}

// ─── TOOLS ──────────────────────────────────────────────────────────────────

server.tool(
  "list-files",
  "List files and directories in a path within the workspace",
  {
    directory: z.string().default(".").describe("Directory path relative to workspace root"),
  },
  async ({ directory }) => {
    try {
      const fullPath = resolveSafePath(directory);
      const entries = await fs.readdir(fullPath, { withFileTypes: true });

      if (entries.length === 0) {
        return {
          content: [{ type: "text", text: `Directory "${directory}" is empty` }],
        };
      }

      const lines = [`Contents of: ${directory}\n`];

      for (const entry of entries.sort((a, b) => a.name.localeCompare(b.name))) {
        if (entry.isDirectory()) {
          lines.push(`📁 ${entry.name}/`);
        } else {
          try {
            const stat = await fs.stat(path.join(fullPath, entry.name));
            lines.push(`📄 ${entry.name} (${formatFileSize(stat.size)})`);
          } catch {
            lines.push(`📄 ${entry.name}`);
          }
        }
      }

      return {
        content: [{ type: "text", text: lines.join("\n") }],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error listing directory: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "read-file",
  "Read the contents of a file in the workspace",
  {
    file_path: z.string().describe("File path relative to workspace root"),
  },
  async ({ file_path }) => {
    try {
      const fullPath = resolveSafePath(file_path);
      const stat = await fs.stat(fullPath);

      if (stat.size > 1024 * 1024) {
        return {
          content: [
            {
              type: "text",
              text: `File too large (${formatFileSize(stat.size)}). Maximum 1MB.`,
            },
          ],
          isError: true,
        };
      }

      const content = await fs.readFile(fullPath, "utf-8");

      return {
        content: [
          {
            type: "text",
            text: `File: ${file_path}\nSize: ${formatFileSize(stat.size)}\nModified: ${stat.mtime.toISOString()}\n\n${"─".repeat(40)}\n\n${content}`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error reading file: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "write-file",
  "Write content to a file in the workspace (creates or overwrites)",
  {
    file_path: z.string().describe("File path relative to workspace root"),
    content: z.string().describe("Content to write to the file"),
    create_dirs: z
      .boolean()
      .default(true)
      .describe("Create parent directories if they don't exist"),
  },
  async ({ file_path, content, create_dirs }) => {
    try {
      const fullPath = resolveSafePath(file_path);

      if (create_dirs) {
        await fs.mkdir(path.dirname(fullPath), { recursive: true });
      }

      await fs.writeFile(fullPath, content, "utf-8");
      const stat = await fs.stat(fullPath);

      return {
        content: [
          {
            type: "text",
            text: `File written successfully: ${file_path}\nSize: ${formatFileSize(stat.size)}`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error writing file: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "create-directory",
  "Create a new directory in the workspace",
  {
    dir_path: z.string().describe("Directory path relative to workspace root"),
  },
  async ({ dir_path }) => {
    try {
      const fullPath = resolveSafePath(dir_path);
      await fs.mkdir(fullPath, { recursive: true });
      return {
        content: [{ type: "text", text: `Directory created: ${dir_path}` }],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error creating directory: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "delete-file",
  "Delete a file or empty directory from the workspace",
  {
    path: z.string().describe("Path to delete, relative to workspace root"),
  },
  async ({ path: filePath }) => {
    try {
      const fullPath = resolveSafePath(filePath);
      const stat = await fs.stat(fullPath);

      if (stat.isDirectory()) {
        await fs.rmdir(fullPath); // Only removes empty dirs — intentionally safe
      } else {
        await fs.unlink(fullPath);
      }

      return {
        content: [{ type: "text", text: `Deleted: ${filePath}` }],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error deleting: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "search-files",
  "Search for files containing specific text",
  {
    query: z.string().describe("Text to search for"),
    directory: z.string().default(".").describe("Directory to search in"),
    extension: z.string().optional().describe("File extension filter (e.g., .ts, .md)"),
  },
  async ({ query, directory, extension }) => {
    try {
      const fullPath = resolveSafePath(directory);
      const results: string[] = [];

      async function searchDir(dirPath: string, relativePath: string) {
        const entries = await fs.readdir(dirPath, { withFileTypes: true });

        for (const entry of entries) {
          const entryRelative = path.join(relativePath, entry.name);
          const entryFull = path.join(dirPath, entry.name);

          if (entry.isDirectory()) {
            await searchDir(entryFull, entryRelative);
          } else if (!extension || entry.name.endsWith(extension)) {
            try {
              const content = await fs.readFile(entryFull, "utf-8");
              const lines = content.split("\n");
              const matchingLines = lines
                .map((line, idx) => ({ line, idx: idx + 1 }))
                .filter(({ line }) => line.includes(query));

              if (matchingLines.length > 0) {
                results.push(`\n📄 ${entryRelative}:`);
                matchingLines.forEach(({ line, idx }) => {
                  results.push(`  Line ${idx}: ${line.trim()}`);
                });
              }
            } catch {
              // Skip binary or unreadable files
            }
          }
        }
      }

      await searchDir(fullPath, directory);

      if (results.length === 0) {
        return {
          content: [{ type: "text", text: `No matches found for "${query}"` }],
        };
      }

      return {
        content: [
          {
            type: "text",
            text: `Search results for "${query}":${results.join("\n")}`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Search error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

// Resource: workspace info
server.resource("workspace://info", "Workspace information and statistics", async (uri) => {
  const stat = await fs.stat(SAFE_ROOT).catch(() => null);
  return {
    contents: [
      {
        uri: uri.href,
        mimeType: "application/json",
        text: JSON.stringify(
          {
            root: SAFE_ROOT,
            exists: stat !== null,
            tools: ["list-files", "read-file", "write-file", "create-directory", "delete-file", "search-files"],
          },
          null,
          2
        ),
      },
    ],
  };
});

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error(`File Manager MCP Server running. Workspace: ${SAFE_ROOT}`);
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

**Test with Claude:** *"Create a file called notes.md in my workspace with some todo items, then list what's in the workspace."*

---

> ### 📖 Concept: async/await and Why Tool Handlers Must Handle Errors
>
> Every MCP tool handler is an `async` function. **Async** means the function can pause and wait for things that take time (network requests, file reads, database queries) without blocking everything else.
>
> ```typescript
> // This pauses here while the HTTP request completes,
> // but Node.js keeps handling other things in the meantime:
> const response = await fetch("https://api.example.com/data");
> ```
>
> **Why you must catch errors:** If an `async` function throws an unhandled error, it crashes the tool call — but in an MCP server, an unhandled rejection can crash the *entire server process*, disconnecting Claude Desktop entirely.
>
> Always wrap tool logic in `try/catch` and return `isError: true` on failure:
>
> ```typescript
> // Correct pattern — error reported to Claude, server stays alive:
> async ({ city }) => {
>   try {
>     const data = await fetchWeather(city);
>     return { content: [{ type: "text", text: data }] };
>   } catch (error) {
>     return {
>       content: [{ type: "text", text: `Error: ${error.message}` }],
>       isError: true,   // ← tells Claude the tool failed, but not a crash
>     };
>   }
> }
> ```
>
> `isError: true` is important — without it, Claude treats a failure message as success and may act on wrong information.

### Phase 2 Common Mistakes

| Mistake | What Happens | Fix |
|---------|-------------|-----|
| Using `console.log` for debug output | Corrupts the MCP stdio stream | Always use `console.error` for debugging |
| Not handling async errors | Server crashes silently | Wrap all async calls in try/catch |
| Trusting user-provided paths | Path traversal vulnerability | Always use `path.resolve` + prefix check |
| Returning huge data in tools | Slow responses, context overflow | Add size limits and pagination |
| Not validating with Zod | Runtime crashes on bad input | Use Zod for all tool parameters |

---

## Phase 3 — Integration (Weeks 5–6) {#phase-3}

### What You'll Be Able to Do After Phase 3
- Call Claude API from within MCP tool handlers
- Configure MCP in VS Code
- Chain multiple MCP servers together
- Build end-to-end integrations

---

> ### 📖 Concept: Transport Types — stdio vs SSE
>
> So far all your servers use **stdio transport** (the default). There's a second option: **SSE (Server-Sent Events)**, which runs over HTTP.
>
> | | stdio | SSE (HTTP) |
> |-|-------|-----------|
> | **How it connects** | Claude spawns your process directly | Your server runs as a web server; Claude connects via HTTP |
> | **Best for** | Local tools on the same machine | Remote servers, cloud deployments, shared team tools |
> | **Setup complexity** | Zero — just point to the binary | Needs an HTTP server and a URL |
> | **Security** | Inherits your user's permissions | Needs auth tokens, HTTPS in production |
> | **What you need** | `StdioServerTransport` | `SSEServerTransport` + express/fastify |
>
> **Rule of thumb:** Use stdio for all personal/local development (which is everything in this course). Switch to SSE only when you need to deploy the server somewhere else — like a cloud VM or a shared server your whole team uses.
>
> The great news: switching is mostly just swapping the transport class. Your tools, resources, and prompts code stays identical.

> ### 📖 Concept: simple-git — What It Abstracts
>
> `simple-git` is a Node.js library that wraps the `git` command-line tool. Instead of spawning shell processes and parsing text output yourself:
>
> ```typescript
> // Without simple-git — manual, fragile:
> const { stdout } = await exec('git status --porcelain');
> // parse stdout manually...
>
> // With simple-git — structured, typed:
> const status = await git.status();
> console.log(status.modified);   // string[] of modified files
> console.log(status.current);    // current branch name
> ```
>
> It handles edge cases (detached HEAD, merge conflicts, no commits yet) and returns typed objects rather than raw text. For production git tooling, always use a library rather than shelling out directly.

### Project 4: Git Integration Server

**Goal:** A production-useful MCP server for git operations.

```bash
cd ~/mcp-learning/projects/04-git-server
npm init -y
npm install @modelcontextprotocol/sdk zod simple-git
npm install -D typescript @types/node tsx
```

Create `src/index.ts`:

```typescript
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import simpleGit, { SimpleGit } from "simple-git";
import * as path from "path";
import * as os from "os";

const server = new McpServer({
  name: "git-server",
  version: "1.0.0",
});

function getGit(repoPath: string): SimpleGit {
  return simpleGit(repoPath);
}

function resolveRepoPath(input: string): string {
  if (input === "~" || input === "") return os.homedir();
  if (input.startsWith("~/")) return path.join(os.homedir(), input.slice(2));
  return path.resolve(input);
}

// ─── TOOLS ──────────────────────────────────────────────────────────────────

server.tool(
  "git-status",
  "Get the git status of a repository",
  {
    repo_path: z.string().describe("Path to the git repository"),
  },
  async ({ repo_path }) => {
    try {
      const git = getGit(resolveRepoPath(repo_path));
      const status = await git.status();

      const lines: string[] = [
        `Repository: ${repo_path}`,
        `Branch: ${status.current} ${status.tracking ? `(tracking ${status.tracking})` : ""}`,
        `Ahead: ${status.ahead}, Behind: ${status.behind}`,
        "",
      ];

      if (status.staged.length > 0) {
        lines.push("Staged changes:");
        status.staged.forEach((f) => lines.push(`  ✅ ${f}`));
        lines.push("");
      }

      if (status.modified.length > 0) {
        lines.push("Modified (unstaged):");
        status.modified.forEach((f) => lines.push(`  📝 ${f}`));
        lines.push("");
      }

      if (status.not_added.length > 0) {
        lines.push("Untracked files:");
        status.not_added.forEach((f) => lines.push(`  ❓ ${f}`));
        lines.push("");
      }

      if (status.deleted.length > 0) {
        lines.push("Deleted:");
        status.deleted.forEach((f) => lines.push(`  🗑️ ${f}`));
      }

      if (
        status.staged.length === 0 &&
        status.modified.length === 0 &&
        status.not_added.length === 0 &&
        status.deleted.length === 0
      ) {
        lines.push("Working tree clean");
      }

      return { content: [{ type: "text", text: lines.join("\n") }] };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Git status error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "git-log",
  "Get commit history for a repository",
  {
    repo_path: z.string().describe("Path to the git repository"),
    max_count: z
      .number()
      .int()
      .min(1)
      .max(50)
      .default(10)
      .describe("Maximum number of commits to show"),
    branch: z.string().optional().describe("Branch to show log for (default: current branch)"),
  },
  async ({ repo_path, max_count, branch }) => {
    try {
      const git = getGit(resolveRepoPath(repo_path));
      const options: Record<string, string | number> = { "--max-count": max_count };
      if (branch) options[branch] = "";

      const log = await git.log(options);

      if (log.total === 0) {
        return { content: [{ type: "text", text: "No commits found" }] };
      }

      const lines = [`Commit history (${log.total} shown):\n`];

      log.all.forEach((commit) => {
        lines.push(
          `${commit.hash.slice(0, 8)} | ${commit.date.slice(0, 10)} | ${commit.author_name}\n` +
            `  ${commit.message}\n`
        );
      });

      return { content: [{ type: "text", text: lines.join("\n") }] };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Git log error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "git-diff",
  "Show changes in the working tree or between commits",
  {
    repo_path: z.string().describe("Path to the git repository"),
    staged: z.boolean().default(false).describe("Show staged changes (--staged flag)"),
    file_path: z.string().optional().describe("Limit diff to a specific file"),
  },
  async ({ repo_path, staged, file_path }) => {
    try {
      const git = getGit(resolveRepoPath(repo_path));
      const args: string[] = [];

      if (staged) args.push("--staged");
      if (file_path) args.push("--", file_path);

      const diff = await git.diff(args);

      if (!diff) {
        return {
          content: [
            {
              type: "text",
              text: staged ? "No staged changes" : "No unstaged changes",
            },
          ],
        };
      }

      const lines = diff.split("\n");
      // Truncate very large diffs
      const truncated = lines.length > 200;
      const output = truncated
        ? lines.slice(0, 200).join("\n") + "\n\n... (truncated, showing first 200 lines)"
        : diff;

      return { content: [{ type: "text", text: output }] };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Git diff error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "git-branches",
  "List all branches in a repository",
  {
    repo_path: z.string().describe("Path to the git repository"),
    include_remote: z.boolean().default(false).describe("Include remote tracking branches"),
  },
  async ({ repo_path, include_remote }) => {
    try {
      const git = getGit(resolveRepoPath(repo_path));
      const branches = await git.branch(include_remote ? ["-a"] : []);

      const lines = [`Branches in ${repo_path}:\n`];

      Object.entries(branches.branches).forEach(([name, info]) => {
        const current = name === branches.current ? "▶ " : "  ";
        lines.push(`${current}${name} — ${info.commit.slice(0, 8)} ${info.label}`);
      });

      return { content: [{ type: "text", text: lines.join("\n") }] };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Git branches error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

// Prompt: AI-assisted commit message
server.prompt(
  "write-commit-message",
  "Generate a good commit message based on the staged changes",
  {
    repo_path: z.string().describe("Path to the repository"),
    style: z
      .enum(["conventional", "descriptive", "brief"])
      .default("conventional")
      .describe("Commit message style"),
  },
  ({ repo_path, style }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Please write a ${style} git commit message for the repository at "${repo_path}".

First, use the git-diff tool with staged=true to see what changes are staged.
Then write a commit message that:
${
  style === "conventional"
    ? "- Follows Conventional Commits format (feat:, fix:, docs:, refactor:, etc.)\n- Has a concise subject line (max 72 chars)\n- Includes body if changes are complex"
    : style === "descriptive"
    ? "- Has a clear, descriptive subject line\n- Includes a detailed body explaining what and why\n- References any relevant issues"
    : "- Is a single clear line under 50 characters\n- Uses imperative mood (Add, Fix, Update)"
}

Output only the commit message, nothing else.`,
        },
      },
    ],
  })
);

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Git MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

#### VS Code Integration

Create `.vscode/mcp.json` in any project directory:

```json
{
  "servers": {
    "git-tools": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/home/YOUR_USERNAME/mcp-learning/projects/04-git-server/dist/index.js"
      ]
    },
    "file-manager": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/home/YOUR_USERNAME/mcp-learning/projects/03-file-manager/dist/index.js"
      ]
    }
  }
}
```

In VS Code: `Ctrl+Shift+P` → "Claude: Select Tools" to enable your MCP servers.

---

## Phase 4 — Advanced Implementation (Weeks 7–8) {#phase-4}

### What You'll Be Able to Do After Phase 4
- Build servers with database state management
- Implement proper error handling for production
- Profile and optimize slow MCP servers
- Debug issues using logging and inspection tools
- Deploy MCP servers as system services

---

### Project 5: Database Query Server

> ### 📖 Concept: SQLite — A Database That's Just a File
>
> **SQLite** is a full relational database (supports SQL, indexes, transactions, foreign keys) but instead of running as a separate server process, it stores everything in a single `.db` file on disk.
>
> Why SQLite for MCP servers?
> - **Zero setup** — no database server to install or configure
> - **Portable** — the whole database is one file you can copy or delete
> - **Fast enough** — handles millions of rows; more than enough for MCP use cases
> - **No connection management** — open the file, query it, close it
>
> **WAL mode** (Write-Ahead Logging) — you'll see `db.pragma("journal_mode = WAL")` in the code. Here's why it matters:
>
> In the default mode, SQLite locks the entire file for every write. This means if your MCP server is handling two requests at once (Claude is busy), the second one blocks while the first writes.
>
> WAL mode fixes this: reads and writes can happen simultaneously. Writers don't block readers. For an MCP server that might get multiple tool calls in rapid succession, this is a meaningful performance improvement.
>
> ```
> Default mode:  Write → LOCK ENTIRE FILE → Unlock → Next operation
> WAL mode:      Write → Write to WAL log → Reads still work → Checkpoint later
> ```

**Goal:** An MCP server backed by SQLite with full CRUD operations, schema inspection, and query history.

```bash
cd ~/mcp-learning/projects/05-database-server
npm init -y
npm install @modelcontextprotocol/sdk zod better-sqlite3
npm install -D typescript @types/node @types/better-sqlite3 tsx
```

Create `src/database.ts`:

```typescript
import Database from "better-sqlite3";
import * as path from "path";
import * as os from "os";
import * as fs from "fs";

const DB_DIR = path.join(os.homedir(), "mcp-workspace", "databases");
fs.mkdirSync(DB_DIR, { recursive: true });

interface QueryRecord {
  id: number;
  database_name: string;
  sql: string;
  executed_at: string;
  duration_ms: number;
  row_count: number;
  error: string | null;
}

export class DatabaseManager {
  private connections = new Map<string, Database.Database>();
  private historyDb: Database.Database;

  constructor() {
    // Separate DB for query history
    this.historyDb = new Database(path.join(DB_DIR, ".history.db"));
    this.historyDb.exec(`
      CREATE TABLE IF NOT EXISTS query_history (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        database_name TEXT NOT NULL,
        sql TEXT NOT NULL,
        executed_at TEXT NOT NULL,
        duration_ms INTEGER NOT NULL,
        row_count INTEGER NOT NULL,
        error TEXT
      )
    `);
  }

  private getDb(name: string): Database.Database {
    if (!this.connections.has(name)) {
      const dbPath = path.join(DB_DIR, `${name}.db`);
      const db = new Database(dbPath);
      db.pragma("journal_mode = WAL");   // Better concurrent access
      db.pragma("foreign_keys = ON");    // Enforce FK constraints
      this.connections.set(name, db);
    }
    return this.connections.get(name)!;
  }

  listDatabases(): string[] {
    return fs
      .readdirSync(DB_DIR)
      .filter((f) => f.endsWith(".db") && !f.startsWith("."))
      .map((f) => f.replace(".db", ""));
  }

  getSchema(name: string): string {
    const db = this.getDb(name);
    const tables = db
      .prepare(
        "SELECT name, sql FROM sqlite_master WHERE type='table' ORDER BY name"
      )
      .all() as { name: string; sql: string }[];

    if (tables.length === 0) return `Database "${name}" has no tables`;

    return tables
      .map((t) => `-- Table: ${t.name}\n${t.sql};`)
      .join("\n\n");
  }

  executeQuery(
    name: string,
    sql: string
  ): { rows: unknown[]; rowCount: number; duration: number; type: string } {
    const db = this.getDb(name);
    const start = Date.now();
    let rows: unknown[] = [];
    let rowCount = 0;
    let error: string | null = null;
    let queryType = "unknown";

    try {
      const trimmed = sql.trim().toUpperCase();

      // Detect query type
      if (trimmed.startsWith("SELECT") || trimmed.startsWith("WITH")) {
        queryType = "SELECT";
        rows = db.prepare(sql).all();
        rowCount = rows.length;
      } else if (
        trimmed.startsWith("INSERT") ||
        trimmed.startsWith("UPDATE") ||
        trimmed.startsWith("DELETE")
      ) {
        queryType = trimmed.split(" ")[0];
        const result = db.prepare(sql).run();
        rowCount = result.changes;
        rows = [{ changes: result.changes, lastInsertRowid: result.lastInsertRowid }];
      } else {
        queryType = "DDL";
        db.exec(sql);
        rows = [{ message: "Statement executed successfully" }];
      }
    } catch (err) {
      error = err instanceof Error ? err.message : String(err);
      throw err;
    } finally {
      const duration = Date.now() - start;
      this.historyDb
        .prepare(
          `INSERT INTO query_history (database_name, sql, executed_at, duration_ms, row_count, error)
           VALUES (?, ?, ?, ?, ?, ?)`
        )
        .run(name, sql, new Date().toISOString(), duration, rowCount, error);
    }

    return { rows, rowCount, duration: Date.now() - start, type: queryType };
  }

  getHistory(name: string, limit = 20): QueryRecord[] {
    return this.historyDb
      .prepare(
        `SELECT * FROM query_history WHERE database_name = ? ORDER BY executed_at DESC LIMIT ?`
      )
      .all(name, limit) as QueryRecord[];
  }

  getTableInfo(dbName: string, tableName: string): unknown[] {
    const db = this.getDb(dbName);
    return db.prepare(`PRAGMA table_info("${tableName}")`).all();
  }

  close(): void {
    this.connections.forEach((db) => db.close());
    this.historyDb.close();
  }
}
```

Create `src/index.ts`:

```typescript
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import { DatabaseManager } from "./database.js";

const server = new McpServer({
  name: "database-server",
  version: "1.0.0",
});

const manager = new DatabaseManager();

// ─── RESOURCES ──────────────────────────────────────────────────────────────

server.resource("db://databases", "List all available databases", async (uri) => ({
  contents: [
    {
      uri: uri.href,
      mimeType: "application/json",
      text: JSON.stringify({ databases: manager.listDatabases() }, null, 2),
    },
  ],
}));

server.resource(
  new ResourceTemplate("db://{name}/schema", { list: undefined }),
  "Database schema (CREATE TABLE statements)",
  async (uri, { name }) => ({
    contents: [
      {
        uri: uri.href,
        mimeType: "text/plain",
        text: manager.getSchema(name as string),
      },
    ],
  })
);

server.resource(
  new ResourceTemplate("db://{name}/history", { list: undefined }),
  "Recent query history for a database",
  async (uri, { name }) => {
    const history = manager.getHistory(name as string);
    const lines = history.map(
      (h) =>
        `[${h.executed_at}] ${h.duration_ms}ms | ${h.row_count} rows\n${h.sql}${h.error ? `\nERROR: ${h.error}` : ""}`
    );
    return {
      contents: [
        {
          uri: uri.href,
          mimeType: "text/plain",
          text: lines.join("\n\n─────────────────────────────────\n\n") || "No history yet",
        },
      ],
    };
  }
);

// ─── TOOLS ──────────────────────────────────────────────────────────────────

server.tool(
  "sql-query",
  "Execute a SQL query on a database",
  {
    database: z.string().describe("Database name"),
    sql: z.string().describe("SQL statement to execute"),
  },
  async ({ database, sql }) => {
    try {
      const result = manager.executeQuery(database, sql);

      const header = `Executed: ${result.type} | ${result.duration}ms | ${result.rowCount} rows affected/returned\n\n`;

      if (result.rows.length === 0) {
        return { content: [{ type: "text", text: `${header}No rows returned` }] };
      }

      // Format as a simple table
      const rows = result.rows as Record<string, unknown>[];
      const columns = Object.keys(rows[0]);
      const colWidths = columns.map((col) =>
        Math.max(
          col.length,
          ...rows.map((r) => String(r[col] ?? "NULL").length)
        )
      );

      const separator = colWidths.map((w) => "─".repeat(w)).join("─┼─");
      const headerRow = columns.map((col, i) => col.padEnd(colWidths[i])).join(" │ ");
      const dataRows = rows
        .slice(0, 50) // Limit display to 50 rows
        .map((row) =>
          columns.map((col, i) => String(row[col] ?? "NULL").padEnd(colWidths[i])).join(" │ ")
        );

      const table = [headerRow, separator, ...dataRows].join("\n");
      const truncationNote =
        result.rows.length > 50 ? `\n\n(Showing 50 of ${result.rows.length} rows)` : "";

      return { content: [{ type: "text", text: `${header}${table}${truncationNote}` }] };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `SQL Error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "create-table",
  "Create a new table in a database with a defined schema",
  {
    database: z.string().describe("Database name (creates new db if not exists)"),
    table_name: z.string().describe("Table name"),
    columns: z
      .array(
        z.object({
          name: z.string(),
          type: z.enum(["TEXT", "INTEGER", "REAL", "BLOB", "NUMERIC"]),
          primary_key: z.boolean().default(false),
          not_null: z.boolean().default(false),
          default_value: z.string().optional(),
        })
      )
      .describe("Column definitions"),
  },
  async ({ database, table_name, columns }) => {
    const columnDefs = columns.map((col) => {
      let def = `${col.name} ${col.type}`;
      if (col.primary_key) def += " PRIMARY KEY";
      if (col.not_null && !col.primary_key) def += " NOT NULL";
      if (col.default_value !== undefined) def += ` DEFAULT ${col.default_value}`;
      return def;
    });

    const sql = `CREATE TABLE IF NOT EXISTS ${table_name} (\n  ${columnDefs.join(",\n  ")}\n)`;

    try {
      manager.executeQuery(database, sql);
      return {
        content: [
          {
            type: "text",
            text: `Table "${table_name}" created in database "${database}"\n\nSQL:\n${sql}`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Create table error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "insert-data",
  "Insert rows into a table",
  {
    database: z.string(),
    table_name: z.string(),
    rows: z
      .array(z.record(z.unknown()))
      .min(1)
      .describe("Array of objects to insert"),
  },
  async ({ database, table_name, rows }) => {
    if (rows.length === 0) {
      return { content: [{ type: "text", text: "No rows provided" }], isError: true };
    }

    const columns = Object.keys(rows[0] as Record<string, unknown>);
    const placeholders = columns.map(() => "?").join(", ");
    const sql = `INSERT INTO ${table_name} (${columns.join(", ")}) VALUES (${placeholders})`;

    try {
      let inserted = 0;
      for (const row of rows) {
        const values = columns.map((col) => (row as Record<string, unknown>)[col]);
        manager.executeQuery(database, `INSERT INTO ${table_name} (${columns.join(", ")}) VALUES (${values.map((v) => JSON.stringify(v)).join(", ")})`);
        inserted++;
      }

      return {
        content: [{ type: "text", text: `Inserted ${inserted} row(s) into "${table_name}"` }],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Insert error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

// Prompt: Natural language to SQL
server.prompt(
  "nl-to-sql",
  "Convert natural language question to SQL query",
  {
    database: z.string().describe("Database to query"),
    question: z.string().describe("Natural language question"),
  },
  ({ database, question }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `I need to query the database "${database}".

First, read the schema using the resource "db://${database}/schema" to understand the tables and columns.

Then convert this question to SQL and execute it:
"${question}"

Steps:
1. Read the schema
2. Write the appropriate SQL query
3. Execute it using the sql-query tool
4. Explain the results in plain language`,
        },
      },
    ],
  })
);

// Cleanup on exit
process.on("SIGINT", () => {
  manager.close();
  process.exit(0);
});

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Database MCP Server running on stdio");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

**Test with Claude:**
1. *"Create a database called 'library' with a books table (title, author, year, genre)"*
2. *"Insert 5 classic books into the library database"*
3. *"What books were written before 1900 in the library?"*

---

### Week 8: Debugging, Performance & Production

#### MCP Debugging Techniques

**Method 1: Enable verbose logging**

```typescript
// Add to any server
import { createLogger } from "@modelcontextprotocol/sdk/server/stdio.js";

// Log all incoming requests
server.server.setRequestHandler(/* any schema */, async (request) => {
  console.error(`[DEBUG] Request: ${JSON.stringify(request, null, 2)}`);
  // ... handle
});
```

**Method 2: Use MCP Inspector**

> ### 📖 Concept: MCP Inspector — A Browser-Based Debugger for Your Server
>
> The **MCP Inspector** is a web interface that connects to your server and lets you:
> - See all tools, resources, and prompts your server advertises
> - Call any tool with custom arguments and see the raw response
> - Read any resource and see the exact content returned
> - View the full JSON-RPC message log in real time
>
> Think of it as *Postman/Insomnia, but for MCP servers* — instead of testing REST APIs, you're testing MCP servers. It's the fastest way to verify your server works correctly *before* connecting it to Claude Desktop.
>
> **Typical debugging workflow:**
> ```
> 1. Make a change to your server code
> 2. Run npm run build
> 3. Open MCP Inspector at http://localhost:5173
> 4. Call the tool/resource directly
> 5. See the exact JSON response and any errors
> 6. Fix issues in code → repeat from step 2
> ```
> This is much faster than editing Claude Desktop config and restarting the app every time.

```bash
npm install -g @modelcontextprotocol/inspector

# Inspect your server
mcp-inspector node /path/to/your/dist/index.js
```

Open http://localhost:5173 to see a visual interface for testing your server.

**Method 3: Log file approach**

```typescript
import * as fs from "fs";

const logFile = fs.createWriteStream(`/tmp/mcp-debug-${Date.now()}.log`, { flags: "a" });

function debugLog(message: string, data?: unknown) {
  const line = `[${new Date().toISOString()}] ${message}${data ? "\n" + JSON.stringify(data, null, 2) : ""}\n`;
  logFile.write(line);
}

// Use in your handlers:
// debugLog("Tool called: get-weather", { city });
```

**Method 4: Test with raw JSON-RPC**

```bash
# Save test messages
cat > /tmp/test-messages.jsonl << 'EOF'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"your-tool","arguments":{"param":"value"}}}
EOF

node dist/index.js < /tmp/test-messages.jsonl
```

#### Performance Optimization Patterns

```typescript
// Pattern 1: Cache expensive computations
const cache = new Map<string, { value: unknown; expiresAt: number }>();

function withCache<T>(key: string, ttlMs: number, fn: () => Promise<T>): Promise<T> {
  const cached = cache.get(key);
  if (cached && Date.now() < cached.expiresAt) {
    return Promise.resolve(cached.value as T);
  }
  return fn().then((value) => {
    cache.set(key, { value, expiresAt: Date.now() + ttlMs });
    return value;
  });
}

// Usage in a tool:
// const data = await withCache(`weather:${city}`, 5 * 60 * 1000, () => fetchWeatherData(coords));

// Pattern 2: Timeout wrapper
function withTimeout<T>(promise: Promise<T>, ms: number, label: string): Promise<T> {
  const timeout = new Promise<never>((_, reject) =>
    setTimeout(() => reject(new Error(`${label} timed out after ${ms}ms`)), ms)
  );
  return Promise.race([promise, timeout]);
}

// Pattern 3: Retry with exponential backoff
async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  baseDelayMs = 500
): Promise<T> {
  let lastError: Error | undefined;
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error instanceof Error ? error : new Error(String(error));
      if (attempt < maxRetries) {
        await new Promise((r) => setTimeout(r, baseDelayMs * Math.pow(2, attempt)));
      }
    }
  }
  throw lastError;
}
```

#### Deploy as a System Service (Linux)

Create `/etc/systemd/user/mcp-weather.service`:

```ini
[Unit]
Description=MCP Weather Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/node /home/YOUR_USERNAME/mcp-learning/projects/02-weather-server/dist/index.js
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable mcp-weather
systemctl --user start mcp-weather
systemctl --user status mcp-weather
```

---

## Phase 5 — Specialization (Weeks 9–10) {#phase-5}

### Project 6: Claude-Powered Chat Enhancement

**Goal:** An MCP server that augments Claude with persistent memory, conversation history, and dynamic tool enhancement.

```bash
cd ~/mcp-learning/projects/06-chat-enhancement
npm install @modelcontextprotocol/sdk zod @anthropic-ai/sdk better-sqlite3
npm install -D typescript @types/node @types/better-sqlite3 tsx
```

Create `src/index.ts`:

```typescript
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import Anthropic from "@anthropic-ai/sdk";
import Database from "better-sqlite3";
import * as path from "path";
import * as os from "os";
import * as fs from "fs";
import * as crypto from "crypto";

const server = new McpServer({
  name: "chat-enhancement",
  version: "1.0.0",
});

const client = new Anthropic();

// Persistent memory database
const DB_PATH = path.join(os.homedir(), "mcp-workspace", "chat-memory.db");
fs.mkdirSync(path.dirname(DB_PATH), { recursive: true });

const db = new Database(DB_PATH);
db.exec(`
  CREATE TABLE IF NOT EXISTS memories (
    id TEXT PRIMARY KEY,
    category TEXT NOT NULL,
    content TEXT NOT NULL,
    importance INTEGER DEFAULT 5,
    created_at TEXT NOT NULL,
    accessed_at TEXT NOT NULL,
    access_count INTEGER DEFAULT 0
  );

  CREATE TABLE IF NOT EXISTS sessions (
    id TEXT PRIMARY KEY,
    title TEXT,
    created_at TEXT NOT NULL,
    message_count INTEGER DEFAULT 0
  );

  CREATE TABLE IF NOT EXISTS messages (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    role TEXT NOT NULL,
    content TEXT NOT NULL,
    created_at TEXT NOT NULL,
    FOREIGN KEY (session_id) REFERENCES sessions(id)
  );
`);

// ─── MEMORY TOOLS ───────────────────────────────────────────────────────────

server.tool(
  "save-memory",
  "Save an important piece of information to persistent memory",
  {
    content: z.string().describe("The information to remember"),
    category: z
      .enum(["preference", "fact", "task", "person", "project", "other"])
      .describe("Category of the memory"),
    importance: z
      .number()
      .int()
      .min(1)
      .max(10)
      .default(5)
      .describe("Importance level (1-10, 10 = critical)"),
  },
  async ({ content, category, importance }) => {
    const id = crypto.randomUUID();
    const now = new Date().toISOString();

    db.prepare(
      `INSERT INTO memories (id, category, content, importance, created_at, accessed_at)
       VALUES (?, ?, ?, ?, ?, ?)`
    ).run(id, category, content, importance, now, now);

    return {
      content: [
        {
          type: "text",
          text: `Memory saved (ID: ${id.slice(0, 8)}...)\nCategory: ${category} | Importance: ${importance}/10\nContent: ${content}`,
        },
      ],
    };
  }
);

server.tool(
  "recall-memories",
  "Search and retrieve memories by keyword or category",
  {
    query: z.string().optional().describe("Keywords to search for"),
    category: z
      .enum(["preference", "fact", "task", "person", "project", "other", "all"])
      .default("all"),
    limit: z.number().int().min(1).max(20).default(10),
  },
  async ({ query, category, limit }) => {
    let sql = `SELECT * FROM memories`;
    const params: unknown[] = [];

    const conditions: string[] = [];
    if (category !== "all") {
      conditions.push("category = ?");
      params.push(category);
    }
    if (query) {
      conditions.push("content LIKE ?");
      params.push(`%${query}%`);
    }

    if (conditions.length > 0) {
      sql += ` WHERE ${conditions.join(" AND ")}`;
    }

    sql += ` ORDER BY importance DESC, accessed_at DESC LIMIT ?`;
    params.push(limit);

    const memories = db.prepare(sql).all(...params) as {
      id: string;
      category: string;
      content: string;
      importance: number;
      created_at: string;
    }[];

    // Update access tracking
    memories.forEach((m) => {
      db.prepare(
        `UPDATE memories SET accessed_at = ?, access_count = access_count + 1 WHERE id = ?`
      ).run(new Date().toISOString(), m.id);
    });

    if (memories.length === 0) {
      return {
        content: [{ type: "text", text: "No memories found matching your criteria" }],
      };
    }

    const lines = memories.map(
      (m) =>
        `[${m.category.toUpperCase()}] Importance: ${m.importance}/10\n${m.content}\n(Saved: ${new Date(m.created_at).toLocaleDateString()})`
    );

    return {
      content: [
        {
          type: "text",
          text: `Found ${memories.length} memories:\n\n${lines.join("\n\n─────────────────\n\n")}`,
        },
      ],
    };
  }
);

// ─── CONVERSATION TOOLS ─────────────────────────────────────────────────────

server.tool(
  "start-session",
  "Start a new conversation session with a title",
  {
    title: z.string().optional().describe("Session title (auto-generated if not provided)"),
  },
  async ({ title }) => {
    const id = crypto.randomUUID();
    const now = new Date().toISOString();
    const sessionTitle = title || `Session ${new Date().toLocaleDateString()} ${new Date().toLocaleTimeString()}`;

    db.prepare(`INSERT INTO sessions (id, title, created_at) VALUES (?, ?, ?)`).run(
      id,
      sessionTitle,
      now
    );

    return {
      content: [
        {
          type: "text",
          text: `Session started: "${sessionTitle}"\nID: ${id}`,
        },
      ],
    };
  }
);

server.tool(
  "summarize-with-claude",
  "Use Claude to summarize a long text",
  {
    text: z.string().describe("Text to summarize"),
    style: z
      .enum(["brief", "detailed", "bullet-points", "executive"])
      .default("brief")
      .describe("Summary style"),
    max_length: z
      .number()
      .int()
      .min(50)
      .max(500)
      .default(150)
      .describe("Maximum summary length in words"),
  },
  async ({ text, style, max_length }) => {
    const styleInstructions: Record<string, string> = {
      brief: "Write a brief, single-paragraph summary.",
      detailed: "Write a detailed summary covering all main points.",
      "bullet-points": "Summarize as 3-5 concise bullet points.",
      executive: "Write an executive summary suitable for a business audience.",
    };

    try {
      const message = await client.messages.create({
        model: "claude-haiku-4-5-20251001",
        max_tokens: 1024,
        system: `You are a summarization assistant. ${styleInstructions[style]} Keep the summary under ${max_length} words.`,
        messages: [
          {
            role: "user",
            content: `Please summarize the following text:\n\n${text}`,
          },
        ],
      });

      const summary =
        message.content[0].type === "text" ? message.content[0].text : "Summary unavailable";

      return {
        content: [
          {
            type: "text",
            text: `Summary (${style}):\n\n${summary}`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Summarization error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "classify-text",
  "Use Claude to classify text into categories",
  {
    text: z.string().describe("Text to classify"),
    categories: z.array(z.string()).min(2).describe("List of possible categories"),
    multi_label: z
      .boolean()
      .default(false)
      .describe("Allow multiple categories to be assigned"),
  },
  async ({ text, categories, multi_label }) => {
    try {
      const message = await client.messages.create({
        model: "claude-haiku-4-5-20251001",
        max_tokens: 256,
        system: `You are a text classifier. Classify the given text into ${multi_label ? "one or more" : "exactly one"} of the provided categories. Respond with only the category name(s), ${multi_label ? "comma-separated if multiple" : "nothing else"}.`,
        messages: [
          {
            role: "user",
            content: `Categories: ${categories.join(", ")}\n\nText: ${text}`,
          },
        ],
      });

      const result =
        message.content[0].type === "text" ? message.content[0].text.trim() : "Unknown";

      return {
        content: [
          {
            type: "text",
            text: `Classification result: ${result}`,
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Classification error: ${error instanceof Error ? error.message : String(error)}`,
          },
        ],
        isError: true,
      };
    }
  }
);

// ─── RESOURCES ──────────────────────────────────────────────────────────────

server.resource("memory://all", "All stored memories organized by category", async (uri) => {
  const memories = db
    .prepare(`SELECT * FROM memories ORDER BY category, importance DESC`)
    .all() as { category: string; content: string; importance: number; created_at: string }[];

  const byCategory: Record<string, typeof memories> = {};
  memories.forEach((m) => {
    if (!byCategory[m.category]) byCategory[m.category] = [];
    byCategory[m.category].push(m);
  });

  const lines: string[] = [`# Memory Store (${memories.length} total)\n`];
  Object.entries(byCategory).forEach(([cat, mems]) => {
    lines.push(`## ${cat.charAt(0).toUpperCase() + cat.slice(1)} (${mems.length})`);
    mems.forEach((m) => {
      lines.push(`- [${m.importance}/10] ${m.content}`);
    });
    lines.push("");
  });

  return {
    contents: [{ uri: uri.href, mimeType: "text/markdown", text: lines.join("\n") }],
  };
});

// Cleanup
process.on("SIGINT", () => {
  db.close();
  process.exit(0);
});

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Chat Enhancement MCP Server running");
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

> **Note:** This project requires an Anthropic API key. Set it: `export ANTHROPIC_API_KEY="your-key-here"`

---

## Complete Projects Reference {#projects}

### Quick Setup for All Projects

```bash
# One-time: set up all projects
cd ~/mcp-learning/projects

for dir in 01-hello-world 02-weather-server 03-file-manager 04-git-server 05-database-server 06-chat-enhancement; do
  echo "Building $dir..."
  cd $dir && npm install && npm run build && cd ..
done
```

### Master Claude Desktop Config (all servers)

```json
{
  "mcpServers": {
    "hello-world": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/01-hello-world/dist/index.js"]
    },
    "weather": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/02-weather-server/dist/index.js"]
    },
    "file-manager": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/03-file-manager/dist/index.js"]
    },
    "git-tools": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/04-git-server/dist/index.js"]
    },
    "database": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/05-database-server/dist/index.js"]
    },
    "chat-enhancement": {
      "command": "node",
      "args": ["/home/YOUR_USERNAME/mcp-learning/projects/06-chat-enhancement/dist/index.js"],
      "env": {
        "ANTHROPIC_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

---

## Troubleshooting Guide {#troubleshooting}

### Claude Desktop Shows No Tools

**Symptoms:** The hammer icon doesn't appear, or Claude says it has no tools.

```bash
# Check 1: Is the server binary working?
node /path/to/dist/index.js
# Expected: hangs waiting for input (that's correct behavior)
# If it exits immediately: there's a startup error

# Check 2: Is the path in config correct?
cat ~/.config/Claude/claude_desktop_config.json

# Check 3: View Claude Desktop logs
# macOS: ~/Library/Logs/Claude/mcp*.log
# Linux: ~/.config/Claude/logs/
cat ~/.config/Claude/logs/mcp-hello-world.log 2>/dev/null || echo "No log file found"

# Check 4: Validate JSON config syntax
node -e "JSON.parse(require('fs').readFileSync('~/.config/Claude/claude_desktop_config.json', 'utf8'))"
```

**Most common causes:**
- Wrong path to `dist/index.js`
- Forgot to run `npm run build`
- JSON syntax error in config (trailing commas, missing quotes)
- Node.js not in PATH when Claude Desktop starts

**Fix for PATH issue:**

```json
{
  "mcpServers": {
    "my-server": {
      "command": "/usr/local/bin/node",
      "args": ["/full/path/to/dist/index.js"]
    }
  }
}
```

Find your node path: `which node`

---

### Server Crashes on Startup

**Symptom:** Server starts but immediately exits.

```bash
# Run directly to see the error
node dist/index.js 2>&1
```

**Common causes:**

| Error | Cause | Fix |
|-------|-------|-----|
| `Cannot find module` | Wrong import path or missing build | Run `npm run build`, check import extensions |
| `ERR_REQUIRE_ESM` | Mixing CJS and ESM | Add `"type": "module"` to `package.json` |
| `Cannot find package` | Missing npm install | Run `npm install` |
| `SyntaxError` | TypeScript not compiled | Run `npm run build` |

---

### Tool Not Found Error

**Symptom:** Claude tries to call a tool and gets "Tool not found"

```bash
# List tools your server actually exposes
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | node dist/index.js
```

Check that the tool name in the response exactly matches what Claude is using.

---

### Stdio Corruption / Garbled Output

**Symptom:** MCP protocol breaks, responses are malformed.

**Cause:** You used `console.log()` instead of `console.error()` in your server.

MCP uses stdout for protocol messages. `console.log` writes to stdout, which corrupts the stream.

```typescript
// WRONG - corrupts MCP stream:
console.log("Debug info");

// CORRECT - goes to stderr (safe for debugging):
console.error("Debug info");
```

---

### TypeScript Build Errors

```bash
# Common: "cannot use import/export" with ts-node
# Solution: Use tsx instead
npx tsx src/index.ts

# Common: Module resolution errors
# In tsconfig.json, ensure:
# "module": "Node16"
# "moduleResolution": "Node16"

# Common: Missing .js extensions in imports
# TypeScript with ESM requires .js extensions in imports even for .ts files:
import { foo } from "./foo.js"; // Not "./foo" or "./foo.ts"
```

---

### Resource Not Updating

**Symptom:** Resource returns stale data.

MCP clients cache resources. To bust the cache:

```typescript
// Option 1: Include a timestamp in the URI
// "data://feed?t=1234567890"

// Option 2: Send a resource change notification (requires low-level API)
server.server.notification({
  method: "notifications/resources/updated",
  params: { uri: "data://feed" }
});
```

---

### Performance Issues (Slow Tools)

```bash
# Profile your server's response time
time echo '...your test JSON...' | node dist/index.js

# If a specific tool is slow, add timing:
const start = performance.now();
const result = await expensiveOperation();
console.error(`Operation took ${(performance.now() - start).toFixed(0)}ms`);
```

**Quick wins:**
- Add response caching for external API calls
- Use `Promise.all()` for parallel async operations
- Add database indexes for query-heavy tools
- Set connection pool limits for database servers

---

## 10-Week Milestones Summary

| Week | Milestone | Deliverable |
|------|-----------|-------------|
| 1 | First working server | Hello World with 3 tools running in Claude Desktop |
| 2 | Resources & Prompts | Extended server with dynamic resources |
| 3 | Live data resource server | Weather server with real API calls |
| 4 | Tool server with file ops | File Manager with security sandboxing |
| 5 | Real-world utility server | Git server with AI-assisted commit messages |
| 6 | VS Code integration | All servers working in VS Code + Claude Desktop |
| 7 | Complex stateful server | Database server with query history |
| 8 | Production patterns | Debugging setup, caching, retry logic |
| 9 | Claude API integration | Chat Enhancement with persistent memory |
| 10 | Production deployment | Systemd services, monitoring, full portfolio |

---

## Success Metrics

By the end of Week 10, you should be able to:

- [ ] Create an MCP server in under 30 minutes from scratch
- [ ] Debug any MCP connectivity issue using the troubleshooting methods above
- [ ] Explain the stdio transport, JSON-RPC protocol, and tool/resource/prompt distinction
- [ ] Deploy an MCP server as a production system service
- [ ] Build a server for a new use case without referring to examples
- [ ] Optimize a slow server using caching and profiling techniques

---

## Resources {#resources}

### Official Sources (Always Current)

| Resource | URL | Use For |
|----------|-----|---------|
| MCP Specification | https://modelcontextprotocol.io/specification | Protocol reference |
| TypeScript SDK | https://github.com/modelcontextprotocol/typescript-sdk | Source, examples, changelog |
| Official Examples | https://github.com/modelcontextprotocol/servers | Real production server examples |
| Claude API Docs | https://docs.anthropic.com/en/api | Integration with Claude |

### Key SDK Methods Reference

```typescript
// Server setup
const server = new McpServer({ name, version });

// Register a tool
server.tool(name, description, zodSchema, async handler);

// Register a static resource
server.resource(uri, description, async handler);

// Register a dynamic resource template
server.resource(new ResourceTemplate("pattern://{param}", { list: undefined }), desc, handler);

// Register a prompt
server.prompt(name, description, zodSchema, handler);

// Connect to stdio transport
const transport = new StdioServerTransport();
await server.connect(transport);

// Tool handler return type
return {
  content: [{ type: "text", text: "result" }],
  isError: false, // set true to signal tool error to client
};

// Resource handler return type
return {
  contents: [{ uri: uri.href, mimeType: "text/plain", text: "content" }]
};
```

### Community & Help

- **MCP Discord:** discord.gg/anthropic (search #mcp channel)
- **GitHub Issues:** github.com/modelcontextprotocol/typescript-sdk/issues
- **Anthropic Forum:** forum.anthropic.com

### Recommended Reading (in order)

1. [MCP Introduction](https://modelcontextprotocol.io/introduction) — 10-minute read, enough theory to proceed
2. [Building Your First Server](https://modelcontextprotocol.io/quickstart/server) — Official quickstart
3. [Example Servers Source](https://github.com/modelcontextprotocol/servers/tree/main/src) — Read the filesystem and git examples

---

*Last updated: April 2026 | SDK version: @modelcontextprotocol/sdk ^1.0.0 | Node.js: v20+*
