# BlenderMCP - AI-Powered Blender Control

BlenderMCP transforms Blender into a fully controllable AI agent by connecting it to Claude AI through the Model Context Protocol (MCP). This enables intelligent, iterative 3D scene creation through natural language commands.

## What Makes This Different

Traditional AI tools for 3D work on a simple "prompt → output" model. BlenderMCP introduces a **continuous feedback loop** where the AI can:

- **Observe** the Blender viewport in real-time
- **Analyze** what's been created
- **Refine** the output based on what it sees
- **Learn** from mistakes and automatically correct them
- **Iterate** through complex multi-step workflows

This transforms single-shot prompts into intelligent, iterative scene creation. The AI doesn't just execute commands—it understands context, evaluates results, and improves dynamically.

## Key Capabilities

**Intelligent Iteration**
- Continuous back-and-forth communication between Claude and Blender
- AI observes viewport screenshots to understand the current state
- Autonomous refinement based on visual feedback
- Learns and adapts throughout the creation process

**Complex Workflows**
- Multi-step scene creation (modeling → texturing → lighting → camera setup)
- Handles complete environment creation from high-level descriptions
- Executes intricate operations through intelligent task breakdown
- Manages dependencies and relationships between objects automatically

**Full Scene Control**
- Create, modify, and delete 3D objects
- Apply and adjust materials, textures, and colors
- Control lighting, cameras, and environment settings
- Execute custom Python code directly in Blender
- Inspect and query scene information

**Asset Integration**
- Download models and textures from Poly Haven
- Generate 3D models with Hyper3D Rodin
- Search and import Sketchfab models
- Apply HDRIs for realistic lighting

## How It Works

BlenderMCP consists of two components that work together:

1. **Blender Addon**: Runs a server inside Blender that receives and executes commands
2. **MCP Server**: Connects Claude AI to the Blender addon, enabling two-way communication

The AI can see what's in your scene, make changes, observe the results, and continue refining until the desired outcome is achieved. It's like having an intelligent assistant that understands 3D workflows.

## Example Use Cases

- "Create a low poly dungeon scene with a dragon guarding treasure"
- "Build a beach environment with realistic lighting and natural assets"
- "Make this car red and metallic with studio lighting"
- "Analyze this reference image and recreate the scene in Blender"
- "Generate a 3D model of a garden gnome and place it in the scene"
- "Point the camera at the subject and switch to isometric view"

## Architecture

**MCP Server Integration**
- Scalable architecture built for future expansion
- Stable real-time script execution
- Supports autonomous decision-making
- Enables complex command pipelines

**Feedback Loop System**
- AI → Command → Blender → Screenshot → AI → Refinement
- Continuous observation and adjustment
- Context-aware scene manipulation
- Intelligent error recovery

## Important Notes

- The system can execute arbitrary Python code in Blender—always save your work before complex operations
- Asset downloads from Poly Haven and other services can be disabled if not needed
- Complex scenes may require the AI to break tasks into smaller steps
- First-time connections may take a moment to establish

## Technical Details

Communication happens through JSON-based protocol over TCP sockets. Commands are sent as structured requests, and responses include status updates and results. The AI maintains full context of the conversation and scene state throughout the session.

## Authors

- [Kushal NS](https://github.com/kushalsrinivas)
- [Rahil Masood](https://github.com/RahilMasood)
- [Thrupthi Bhat](https://github.com/tofuux)
- [Rajatha Prasad](https://github.com/Rajathaaa)
