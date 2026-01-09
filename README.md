# Reasoning Mechanism Implementation Kit

This kit contains the necessary files and instructions to implement the "Reasoning" (Thought Chain) mechanism in your Next.js AI application.

## Prerequisites

Ensure you have the following packages installed in your project:

```bash
npm install ai @ai-sdk/anthropic @ai-sdk/fireworks @ai-sdk/groq framer-motion streamdown classnames
```

## Directory Structure

This kit is organized into `backend` and `frontend` folders.

- `backend/`: Contains the API route and model configuration.
- `frontend/`: Contains the UI components for displaying messages and reasoning.

## Implementation Steps

### 1. Backend Setup

#### A. Configure Models (`lib/models.ts`)
Copy `backend/models.ts` to your project's `lib/models.ts` (or equivalent).
This file configures the providers and enables the `extractReasoningMiddleware` for DeepSeek models and the `thinking` parameter for Claude 3.7.

#### B. Create API Route (`app/api/chat/route.ts`)
Copy `backend/route.ts` to your project's `app/api/chat/route.ts`.
**Key changes to note:**
- `experimental_transform: [smoothStream(...)]`: Improves text streaming.
- `stream.toUIMessageStreamResponse({ sendReasoning: true })`: **CRITICAL**. This enables sending reasoning parts to the client.

### 2. Frontend Setup

#### A. Add Icons (`components/icons.tsx`)
Copy `frontend/icons.tsx` to your `components` folder. These are used for the expand/collapse and spinner animations.

#### B. Implement Messages Component (`components/messages.tsx`)
Copy `frontend/messages.tsx` to your `components` folder.
**Key features:**
- `ReasoningMessagePart` component: Handles the visualization of the reasoning block.
    - Displays "Reasoning..." with a spinner while streaming.
    - Collapses into "Reasoned for a few seconds" after completion.
    - Expandable to show the full thought process.
- `Messages` component: Iterates through message parts and renders `ReasoningMessagePart` when `part.type === 'reasoning'`.

### 3. Usage in Page

In your main chat page (e.g., `app/page.tsx`), use the `useChat` hook from the `ai/react` package and pass the messages to the `Messages` component.

```tsx
import { useChat } from "ai/react";
import { Messages } from "@/components/messages";

export default function ChatPage() {
  const { messages, input, handleInputChange, handleSubmit, status } = useChat();

  return (
    <div className="flex flex-col h-screen">
      <Messages messages={messages} status={status} />
      
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

## How it Works

1.  **Backend**: The `extractReasoningMiddleware` (for DeepSeek) or native support (for Claude) separates the "thought" process from the final answer.
2.  **Stream**: The server sends these as separate parts in the stream.
3.  **Frontend**: The `useChat` hook parses these parts. The `Messages` component detects `part.type === 'reasoning'` and renders the special UI block that can be expanded/collapsed.
