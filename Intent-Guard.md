# Intent Guard
The intent guard ensures that user prompts match an allowed intent category.

## Overview

The package divide intent parsing into two functions:

1. Analyzes the input prompt across common prompt injection patterns
2. Semantically matches input prompt using MiniLM embeddings

## Semantic Intent Matching
This package uses MiniLM embeddings + cosine similarity.

```ts
intent: {
  mode: "semantic",
  allowedIntent: "integration",
  semantic: {
    threshold: 0.7,
    intents: {
      integration: "Azure Blob, APIs, workflows"
    }
  }
}
```