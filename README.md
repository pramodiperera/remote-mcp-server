# 🌦️ Weather MCP Server (Fully Deployed)

## Overview
A production-ready remote MCP server built using FastMCP and Docker.
This project demonstrates how MCP servers are deployed in real-world scenarios, providing real-time weather alerts and forecasts via MCP tools and enabling seamless deployment on cloud platforms.

This MCP server is designed to run remotely and be consumed by MCP clients such as: Cursor, Custom MCP clients, AI agents etc.

This project demonstrates how to:

- Build an MCP server using FastMCP

- Containerize it using Docker

- Deploy it as a remote MCP server accessible over a public endpoint


## Run with the Docker
1. Pull Image
```bash
docker pull pramodi/weather_mcp_server:latest
```
3. Run Container
```bash
docker run --rm -p 8000:8000 pramodi/weather_mcp_server:latest
```
5. Access MCP Server
```bash

#Call weather alerts tool
{
  "tool": "get_alerts",
  "args": {
    "state": "CA"
  }
}

#Call weather forecast tool
{
  "tool": "get_forecast",
  "args": {
    "latitude": 44.500000,
    "longitude": -89.500000
  }
}
```

## Full Deployment Flow

- Build Docker image locally

- Push image to Docker Hub

- Deploy as Remote MCP Server on Render using docker image

- Access MCP server via public URL


#### Tech Stack

- Python 3.12

- FastMCP

- Docker


#### Reference: 
 - [MCP documentation](https://modelcontextprotocol.io/)
 - [FastMCP](https://gofastmcp.com/getting-started/welcome)
