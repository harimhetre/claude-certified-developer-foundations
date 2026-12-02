# Claude Certified Developer -- Foundations

## Day 2 Notes

**Project:** AI Customer Support Platform\
**Stack:** Node.js, Express, TypeScript, Anthropic TypeScript SDK

## 1. Day 2 overview

Topics covered:

-   Stateless Messages API and multi-turn conversations
-   Conversation history and customer isolation
-   Token usage and stop reasons
-   Streaming with the Anthropic SDK
-   Server-Sent Events (SSE)
-   Client-disconnect cancellation
-   Vision API and image input
-   Multer upload handling
-   Image signature validation
-   Structured Outputs and JSON Schema
-   Adaptive Thinking
-   Prompt caching

------------------------------------------------------------------------

## 2. Messages API is stateless

The Messages API does not automatically remember previous requests. Each
request is independent. To support a multi-turn conversation, the
application sends the relevant conversation history with the latest user
message.

``` text
React frontend
    |
    v
Node.js / Express backend
    |-- Load conversation history
    |-- Add latest user message
    |-- Send history to Claude
    v
Anthropic Messages API
    |
    v
Claude response
    |
    v
Backend stores assistant response
```

Example:

``` typescript
const messages = [
  { role: "user" as const, content: "My order number is 5678." },
  { role: "assistant" as const, content: "How can I help with order 5678?" },
  { role: "user" as const, content: "Which order number did I mention?" },
];
```

**Key points** - The application manages conversation memory. - Store
production conversation history in a database such as PostgreSQL. - The
backend decides which messages, summaries or facts to include. - More
history generally means more input tokens. - An in-memory `Map` is
useful for learning, but is not production persistence.

## 3. Conversation isolation and authorization

A conversation ID is not proof that a customer owns a conversation.
Never trust a client-provided ID without checking ownership.

A safer approach: 1. Authenticate the customer. 2. Obtain the customer
ID from a verified session or token. 3. Query the conversation using
both its ID and the authenticated customer ID. 4. Reject access if
ownership does not match.

``` sql
SELECT *
FROM conversations
WHERE id = $1
  AND customer_id = $2;
```

Authentication and authorization belong in the backend. Claude does not
enforce application-level customer ownership.

## 4. Token usage and stop reasons

The Messages API response includes input and output token counts. Track
them for cost and usage monitoring.

``` typescript
return {
  text: response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join(""),
  model: response.model,
  inputTokens: response.usage.input_tokens,
  outputTokens: response.usage.output_tokens,
  stopReason: response.stop_reason,
};
```

  -----------------------------------------------------------------------
  Stop reason                         Meaning
  ----------------------------------- -----------------------------------
  `end_turn`                          Claude completed its response

  `max_tokens`                        Output token limit was reached;
                                      response may be incomplete

  `tool_use`                          Claude is requesting a tool call

  `stop_sequence`                     A configured stop sequence was
                                      encountered

  `pause_turn`                        The turn was paused, for example
                                      during a long-running operation

  `refusal`                           Claude refused the request
  -----------------------------------------------------------------------

Do not treat a `max_tokens` response as a completed answer.

## 5. Anthropic TypeScript SDK and API key configuration

The SDK gives a typed interface to the Anthropic API. This project uses
a separate environment variable so the global `ANTHROPIC_API_KEY`
remains unchanged.

``` typescript
import Anthropic from "@anthropic-ai/sdk";

const apiKey = process.env.TW_ANTHROPIC_API_KEY;

if (!apiKey) {
  throw new Error("TW_ANTHROPIC_API_KEY environment variable is missing");
}

export const anthropic = new Anthropic({ apiKey });
```

Never commit API keys or `.env` / `.envrc` files. Keep secret files in
`.gitignore` and restrict their permissions.

## 6. Streaming responses

A normal request waits for the full response. Streaming delivers
generated text progressively, improving perceived responsiveness.

``` text
Claude generates text
       |
       v
Anthropic SDK receives stream events
       |
       v
Express forwards chunks using SSE
       |
       v
React appends chunks to the visible answer
```

The project's streaming service:

``` typescript
export async function streamMessage(
  history: Message[],
  onText: (text: string) => void,
  signal?: AbortSignal
) {
  const stream = anthropic.messages.stream(
    {
      model: "claude-haiku-5-5",
      max_tokens: 256,
      messages: history,
    },
    { signal }
  );

  stream.on("text", onText);

  const finalMessage = await stream.finalMessage();

  return {
    model: finalMessage.model,
    inputTokens: finalMessage.usage.input_tokens,
    outputTokens: finalMessage.usage.output_tokens,
    stopReason: finalMessage.stop_reason,
  };
}
```

Chunks can split words or sentences. Append each chunk exactly as
received; do not automatically insert spaces between chunks.

## 7. Server-Sent Events (SSE) with Express

SSE sends a sequence of events over one HTTP response. The Express
endpoint sets headers:

``` typescript
res.setHeader("Content-Type", "text/event-stream");
res.setHeader("Cache-Control", "no-cache, no-transform");
res.setHeader("Connection", "keep-alive");
res.flushHeaders();
```

Send an event:

``` typescript
res.write(`data: ${JSON.stringify({ text: chunk })}\n\n`);
```

Send a final event:

``` typescript
res.write(
  `data: ${JSON.stringify({
    done: true,
    usage: {
      inputTokens: result.inputTokens,
      outputTokens: result.outputTokens,
    },
    stopReason: result.stopReason,
  })}\n\n`
);
res.end();
```

The frontend uses `fetch()` with a streaming reader because native
`EventSource` does not support a POST request body.

## 8. Client disconnection and cancellation

If a customer closes the page during generation, the backend should
attempt to cancel upstream generation.

The service accepts an `AbortSignal` and passes it to the SDK request
options:

``` typescript
const stream = anthropic.messages.stream(
  {
    model: "claude-haiku-5-5",
    max_tokens: 256,
    messages: history,
  },
  { signal }
);
```

In Express:

``` typescript
const controller = new AbortController();

res.on("close", () => {
  if (!res.writableEnded) {
    console.log("Client disconnected. Aborting Claude stream.");
    controller.abort();
  }
});
```

Pass the signal to `streamMessage()`:

``` typescript
const result = await streamMessage(
  history,
  (chunk) => {
    assistantResponse += chunk;
    res.write(`data: ${JSON.stringify({ text: chunk })}\n\n`);
  },
  controller.signal
);
```

Before saving the assistant response:

``` typescript
if (controller.signal.aborted) {
  res.end();
  return;
}

addMessage(conversationId, {
  role: "assistant",
  content: assistantResponse,
});
```

**Production considerations** - Cancellation only stops upstream work
when the SDK/API honors and processes the signal. - Tokens already
consumed cannot be refunded. - Distinguish normal completion from
unexpected disconnection. - Do not persist a cancelled partial answer as
a completed assistant message. - Handle abort errors separately from
unexpected failures.

## 9. Vision API: image input

Claude can receive text and image content in the same Messages API
request. In our support platform, a customer can upload a photo of a
damaged product and ask Claude to describe visible damage.

Image content block:

``` typescript
{
  type: "image",
  source: {
    type: "base64",
    media_type: "image/jpeg",
    data: base64Image,
  },
}
```

A user message can contain both text and image blocks:

``` typescript
messages: [
  {
    role: "user",
    content: [
      {
        type: "text",
        text: "Inspect this product image and describe visible damage.",
      },
      {
        type: "image",
        source: {
          type: "base64",
          media_type: "image/jpeg",
          data: base64Image,
        },
      },
    ],
  },
]
```

Convert a Node.js Buffer to Base64:

``` typescript
const base64Image = imageBuffer.toString("base64");
```

**Responsibility boundary:** Claude can describe what appears in an
image. The backend must verify the order, customer ownership, policy and
refund eligibility. Image analysis alone must not approve a refund.

## 10. Image upload with Multer

Install:

``` bash
npm install multer
npm install -D @types/multer
```

`src/config/upload.ts`:

``` typescript
import multer from "multer";

export const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1,
  },
  fileFilter: (_req, file, callback) => {
    const allowedTypes = [
      "image/jpeg",
      "image/png",
      "image/webp",
    ];

    if (!allowedTypes.includes(file.mimetype)) {
      callback(new Error("Only JPEG, PNG and WebP images are allowed"));
      return;
    }

    callback(null, true);
  },
});
```

  Setting             Purpose
  ------------------- ---------------------------------------------
  `memoryStorage()`   Keeps uploaded bytes in a Buffer in memory
  `fileSize`          Limits upload to 5 MB
  `files`             Allows one file
  `fileFilter`        Checks the MIME type supplied by the client

`req.file.buffer` contains the uploaded file bytes.

**Security caveat:** The client can forge its MIME type. MIME filtering
alone is not sufficient.

## 11. Validate actual image format with `file-type`

Install:

``` bash
npm install file-type
```

`src/services/image.service.ts`:

``` typescript
import { fileTypeFromBuffer } from "file-type";

const ALLOWED_IMAGE_TYPES = [
  "image/jpeg",
  "image/png",
  "image/webp",
];

export async function validateImage(buffer: Buffer) {
  const detectedType = await fileTypeFromBuffer(buffer);

  if (
    !detectedType ||
    !ALLOWED_IMAGE_TYPES.includes(detectedType.mime)
  ) {
    throw new Error("Invalid or unsupported image format");
  }

  return {
    mimeType: detectedType.mime,
    extension: detectedType.ext,
  };
}
```

Upload flow:

``` text
Client uploads image
       |
       v
Multer checks size and declared MIME type
       |
       v
file-type checks binary signature (magic bytes)
       |
       v
Backend accepts or rejects image
       |
       v
Validated image can be sent to Claude
```

Signature detection identifies the likely format, but does not prove a
file is safe in every respect. Production systems should consider
malware scanning, image decoding/re-encoding, pixel dimensions,
decompression limits, authentication and secure storage.

## 12. Claude Vision service

A simplified image-analysis service:

``` typescript
export async function analyzeImage(
  imageBuffer: Buffer,
  mediaType: "image/jpeg" | "image/png" | "image/webp",
  question: string
) {
  const base64Image = imageBuffer.toString("base64");

  const response = await anthropic.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 500,
    system: `
      You are an AI customer support image analyst.
      Describe visible product damage objectively.
      Do not make refund or replacement decisions.
      If the image is unclear, explicitly say so.
      Do not assume damage that cannot be observed.
    `,
    messages: [
      {
        role: "user",
        content: [
          { type: "text", text: question },
          {
            type: "image",
            source: {
              type: "base64",
              media_type: mediaType,
              data: base64Image,
            },
          },
        ],
      },
    ],
  });

  return {
    text: response.content
      .filter((block) => block.type === "text")
      .map((block) => block.text)
      .join(""),
    model: response.model,
    inputTokens: response.usage.input_tokens,
    outputTokens: response.usage.output_tokens,
    stopReason: response.stop_reason,
  };
}
```

The project later added Structured Outputs to this request.

## 13. Structured Outputs

Free-form text is useful for people, but backend business logic benefits
from predictable data.

Example structured response:

``` json
{
  "damageDetected": true,
  "damageType": "broken",
  "severity": "high",
  "description": "The mug has a fractured rim.",
  "requiresHumanReview": true
}
```

TypeScript type:

``` typescript
export type DamageAnalysis = {
  damageDetected: boolean;
  damageType: "broken" | "scratched" | "dented" | "other" | "none";
  severity: "low" | "medium" | "high" | "unknown";
  description: string;
  requiresHumanReview: boolean;
};
```

The Messages API request uses `output_config.format` with
`type: "json_schema"`:

``` typescript
output_config: {
  format: {
    type: "json_schema",
    schema: {
      type: "object",
      properties: {
        damageDetected: { type: "boolean" },
        damageType: {
          type: "string",
          enum: ["broken", "scratched", "dented", "other", "none"],
        },
        severity: {
          type: "string",
          enum: ["low", "medium", "high", "unknown"],
        },
        description: { type: "string" },
        requiresHumanReview: { type: "boolean" },
      },
      required: [
        "damageDetected",
        "damageType",
        "severity",
        "description",
        "requiresHumanReview",
      ],
      additionalProperties: false,
    },
  },
},
```

Parse the text block:

``` typescript
const text = response.content
  .filter((block) => block.type === "text")
  .map((block) => block.text)
  .join("");

const analysis: DamageAnalysis = JSON.parse(text);
```

**Schema concepts** - `properties`: expected object fields - `required`:
mandatory fields - `enum`: allowed values -
`additionalProperties: false`: disallows unspecified fields

**Runtime validation matters:** TypeScript types disappear at runtime.
`JSON.parse()` does not validate against a TypeScript type. Structured
Outputs constrains the model response to the schema, but production
applications should still validate at runtime (for example, with Zod)
and handle parsing/API errors.

A schema-compliant response is not necessarily factually correct. The
backend must still apply business rules and authorization.

## 14. Adaptive Thinking

Some tasks require more reasoning than others.

  Task                              Typical reasoning need
  --------------------------------- ------------------------
  Answer support working hours      Low
  Explain a simple return policy    Low / Medium
  Analyse a complicated complaint   Higher
  Investigate conflicting events    Higher

Adaptive Thinking allows supported Claude models to determine when
additional reasoning is useful. Effort settings influence how much
reasoning the model uses.

Illustrative request configuration:

``` typescript
const response = await anthropic.messages.create({
  model: "claude-haiku-5-5",
  max_tokens: 2048,
  thinking: {
    type: "adaptive",
  },
  output_config: {
    effort: "medium",
  },
  messages: [
    {
      role: "user",
      content: "Analyse this complex customer complaint.",
    },
  ],
});
```

Higher effort may increase latency and token consumption. Model support
and available effort levels vary; verify current documentation for the
selected model. Thinking content is not the same as the final
user-facing answer. Do not expose private internal reasoning to
customers.

Older examples may show manually enabled thinking with a token budget.
Do not assume legacy configurations apply to newer models.

## 15. Prompt caching

A customer-support application may repeatedly send stable system
instructions, return policies, product guidance and tool definitions.

Prompt caching can reuse eligible repeated prompt prefixes, reducing
repeated processing cost and often improving latency.

``` text
First request
    |
    v
Stable prompt prefix is processed and cached
    |
    v
Later request with matching prefix
    |
    v
Cached prefix can be reused
    |
    v
New customer message is processed
```

Basic configuration:

``` typescript
const response = await anthropic.messages.create({
  model: "claude-haiku-5-5",
  max_tokens: 256,
  cache_control: {
    type: "ephemeral",
  },
  system: "You are an AI customer support assistant...",
  messages: [
    {
      role: "user",
      content: "What is your return policy?",
    },
  ],
});
```

Caching has eligibility rules and minimum token thresholds. A cache
marker does not guarantee that a cache entry will be created. Cache
durations, model support and pricing can change; check current
documentation.

Good candidates: - Stable system instructions - Repeated policy
documents - Tool definitions - Stable long context

Usually poor candidates: - A unique latest customer message - A one-off
customer image

Keep stable reusable content before variable content. Changes to earlier
prompt content can prevent a later prefix from matching.

Prompt caching does not create permanent memory and does not replace
conversation history.

## 16. Day 2 project structure

``` text
claude-customer-support/
├── src/
│   ├── config/
│   │   ├── anthropic.ts
│   │   └── upload.ts
│   ├── routes/
│   ├── services/
│   │   ├── conversation.service.ts
│   │   ├── claude.service.ts
│   │   └── image.service.ts
│   └── server.ts
├── .envrc
├── .gitignore
├── package.json
└── tsconfig.json
```

### Implemented capabilities

-   Express health endpoint
-   Basic chat endpoint
-   In-memory conversation history for learning
-   Multi-turn Messages API requests
-   Anthropic SDK integration
-   Streaming service
-   SSE endpoint
-   Client-disconnect cancellation
-   Image upload endpoint
-   Multer in-memory file handling
-   MIME filtering and file-size limit
-   Binary signature validation with `file-type`
-   Claude image analysis
-   Structured Outputs for damage analysis

### Not yet production-ready

Further work is still needed: - Persistent conversation storage -
Authentication and conversation ownership checks - Production image
storage and lifecycle management - Runtime validation of model output -
Robust rate-limit and retry handling - Centralized error handling and
observability - Human review and business-policy workflows - Tests for
failure and edge cases

## 17. Day 2 key takeaways

1.  The Messages API is stateless; the application manages conversation
    history.
2.  Customer conversation access must be authorized by the backend.
3.  Inspect token usage and stop reasons.
4.  Streaming improves perceived responsiveness.
5.  SSE lets Express forward generated text progressively.
6.  AbortController can cancel upstream work when a client disconnects.
7.  Claude accepts text and image content together.
8.  Validate uploaded files beyond trusting their declared MIME type.
9.  Structured Outputs makes responses easier for backend systems to
    consume.
10. Structured output does not guarantee factual correctness.
11. Adaptive Thinking helps match reasoning effort to task complexity.
12. Prompt caching can reuse stable prompt prefixes.

## 18. Official documentation

-   [Messages API](https://platform.claude.com/docs/en/api/messages)
-   [TypeScript
    SDK](https://platform.claude.com/docs/en/api/sdks/typescript)
-   [Vision](https://platform.claude.com/docs/en/build-with-claude/vision)
-   [Structured
    Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
-   [Adaptive
    Thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)
-   [Prompt
    Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

API capabilities, model support, pricing and documentation can change.
Verify current Anthropic documentation before making production
configuration decisions.

------------------------------------------------------------------------

**Day 2 complete.**\
Next planned focus: Day 3 --- API integration, errors, retries, rate
limits, timeouts, resilience and file handling.
