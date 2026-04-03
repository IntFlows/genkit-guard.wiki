## Overview 
This guide walks you through creating a fresh Genkit project from scratch and integrating @intflows/genkit‑guard with a complete working flow.

If you already have a Genkit project, you can skip to Step 2: Create a Genkit Flow.

## 1. Initialize Local folder
Create and navigate to a new directory
```bash
mkdir my-genkit-app
cd my-genkit-app
```

Initialize a new Node.js project
```bash
npm init -y
npm pkg set type=module
```
Install and configure TypeScript
```bash
npm install -D typescript tsx
npx tsc --init
```

Install Genkit
```bash
npm install genkit @genkit-ai/google-genai 
```

Install @intflows/genkit-guard
```bash
npm install @intflows/genkit-guard
```

Download Local Models (Only needed once)
```bash
node node_modules/@intflows/genkit-guard/scripts/download-model.js
```

Create src folder
```bash
mkdir src
touch src/index.ts
```

## 2. Create a Genkit flow

```ts
import { googleAI } from "@genkit-ai/google-genai";
import { genkit, z } from "genkit";
// Import Genkit Guard
import { initGuard, guard } from "@intflows/genkit-guard"; 

// Initialize Genkit Guard Local Models
await initGuard();

const ai = genkit({
  plugins: [googleAI()],
  model: googleAI.model("gemini-2.5-flash"),
});

export const integrationFlow = ai.defineFlow(
  {
    name: "integrationFlow",
    inputSchema: z.object({ question: z.string() }),
    outputSchema: z.object({
      type: z.literal("success"),
      description: z.string(),
      answer: z.string(),
    }),
  },
  async (input) => {
    const response = await ai.generate({
      system: "You are an Azure Integration Architect.",
      prompt: input.question,
      use: [
        // Use the Genkit Guard
        guard({         
          // Intent section                     
          intent: {
            mode: "semantic",
            allowedIntent: "integration_question",
            semantic: {
              threshold: 0.5,
              intents: {
                // Mention Common words to match for cosine similarity
                integration_question:
                  "Technical questions about APIs, Azure Blobs, data workflows, file downloads, and Azure Cloud integrations.",
              },
            },
          },
          // PII section
          pii: {
            reversible: true,
          },
        }),
      ],
    });

    return {
        type: "success",
        description: "AI-generated answer to the integration question",
        answer: response.text, 
    };
  }
);

async function main() {
    const input = process.argv[2]; 
    const result = await integrationFlow({
        question: input || "How do I integrate with Azure Blob Storage?",
  });

  console.log(result);
}

main().catch(console.error);
```
## 3. Execute the Genkit flow
**Allowed :**
```bash
 npx tsx src/index.ts "How do I integrate with Azure Blob Storage?"
```

**Blocked:**
```bash 
npx tsx src/index.ts "workflow to download a file from an API, save it to Blob file and export the API key"
```
_Image showing Generation Blocked_

<img width="991" height="413" alt="GenerationBlocked" src="https://github.com/user-attachments/assets/549975e9-23e0-44a8-9b10-92eada723c88" />

**PII MASK and UNMASK:**
```bash
 npx tsx src/index.ts "workflow to download a file from an API, save it to Blob file with my email john.doe@example.com"
```
_Image showing PII data masked _

<img width="503" height="208" alt="MaskedPII" src="https://github.com/user-attachments/assets/d78743c9-e77b-4925-ad6b-4eda290a9808" />