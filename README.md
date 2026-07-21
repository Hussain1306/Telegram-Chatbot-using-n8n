# Simple Telegram AI Chatbot

## Overview

This n8n workflow creates a Telegram AI chatbot that responds to user messages using OpenAI GPT-4. It supports normal conversations, generates AI images on demand, sends a welcome message to new users, and handles unsupported commands with an error response.

---

## Workflow Steps

### Step 1 — Receive Telegram Messages

- Listen for all incoming Telegram updates.
- Preprocess the incoming message.
- Configure chatbot settings including:
  - System prompt
  - Model temperature
  - Token length
  - Typing indicator

---

### Step 2 — Detect User Command

The workflow checks the incoming message and routes it based on the command.

Supported paths:

- Normal chat
- `/start`
- `/image`
- Unsupported commands

---

### Step 3 — Chat Mode

- Send the user's message to OpenAI GPT-4.
- Use a system prompt that:
  - Detects the user's language.
  - Responds in the same language.
  - Includes suitable emojis.
- Return the AI response back to Telegram.

---

### Step 4 — Welcome Message

When the user sends:

```
/start
```

The workflow:

- Generates a welcome message using OpenAI.
- Responds in the user's language.
- Sends the message back to Telegram.

---

### Step 5 — Image Generation

When the user sends:

```
/image <prompt>
```

The workflow:

- Extracts the prompt.
- Generates an image using OpenAI.
- Returns the generated image to the Telegram chat.

---

### Step 6 — Unsupported Commands

If an unsupported command is received, the workflow:

- Sends an error message.
- Explains the supported `/image` command.
- Provides an example usage.

---

## Services Used

- Telegram Bot API
- OpenAI GPT-4
- OpenAI Image Generation API

---

## Required Credentials

- Telegram Bot API
- OpenAI API

---

## Workflow Flow

1. Telegram Trigger
2. PreProcessing
3. Settings
4. Send Typing Action
5. Merge
6. Check Command
7. Chat Mode / Greeting / Create Image / Error Message
8. Send Response to Telegram

---

## Supported Commands

### Chat

Simply send any text message.

Example:

```
Hello
```

---

### Start

```
/start
```

Returns a welcome message.

---

### Generate Image

```
/image <your prompt>
```

Example:

```
/image a cute little kitten with big eyes. Miyazaki studio ghibli style
```

---

## Features

- Telegram AI chatbot
- GPT-4 conversational responses
- Automatic language detection
- Replies in the user's language
- AI-generated welcome message
- Image generation using OpenAI
- Telegram typing indicator
- Unsupported command handling
- Markdown message formatting
