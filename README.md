# Azure OpenAI Playground

A simple, lightweight single-page React-style application to test your Azure OpenAI service.

## Features

- 💬 Chat interface with conversation history
- 📝 Configurable system prompt
- 📊 Real-time token usage tracking (prompt, completion, total, session)
- 🔒 Secure API key handling via backend proxy
- ⚡ Lightweight - no build step required

## Setup

1. **Configure your Azure OpenAI credentials**

   Edit the `.env` file with your Azure OpenAI details:

   ```env
   AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com
   AZURE_OPENAI_API_KEY=your-api-key-here
   AZURE_OPENAI_DEPLOYMENT=your-deployment-name
   AZURE_OPENAI_API_VERSION=2024-02-15-preview
   PORT=3001
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the server**

   ```bash
   npm start
   ```

4. **Open in browser**

   Navigate to `http://localhost:3001`

## Usage

1. **System Prompt**: Set your system instructions in the sidebar to control the AI's behavior
2. **Chat**: Type messages and press Enter or click Send
3. **Token Tracking**: Monitor token usage in real-time
4. **Clear Chat**: Reset the conversation while keeping the system prompt

## Project Structure

```
azure-openai-playground/
├── .env                 # Configuration (not committed to git)
├── .gitignore
├── package.json
├── server.js            # Express backend with Azure OpenAI proxy
├── public/
│   └── index.html       # Single-page application
└── README.md
```

## Configuration Options

| Variable | Description |
|----------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Your Azure OpenAI resource endpoint |
| `AZURE_OPENAI_API_KEY` | API key from Azure portal |
| `AZURE_OPENAI_DEPLOYMENT` | Deployment name (e.g., gpt-4, gpt-35-turbo) |
| `AZURE_OPENAI_API_VERSION` | API version (default: 2024-02-15-preview) |
| `PORT` | Server port (default: 3001) |
