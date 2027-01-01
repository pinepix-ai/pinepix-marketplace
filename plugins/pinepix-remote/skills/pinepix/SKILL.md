---
name: pinepix
description: Use the Pine Pix remote HTTPS MCP server when the user asks to discover Pine Pix models, check credits, estimate generation costs, generate images or videos, track generation jobs, or inspect FlowCanvas workspaces without installing a local CLI.
---

# Pine Pix Remote MCP Workflow

Connect through the packaged remote HTTPS MCP server (`https://api.pinepixai.com/mcp`) using the host's OAuth 2.1 sign-in UI. Never install a local CLI as a substitute inside this plugin, never ask the user for passwords or API keys in chat, and never invent localhost callbacks. If authorization fails, report the exact error and let the user reconnect through the host UI.

## 1. Lock Visual Brief Before Generating

Before the first new image or video generation in a conversation, confirm any unspecified **visual style** (e.g., live-action photorealistic, cinematic film, 3D animated, 2D anime) and **aspect ratio** (`16:9`, `9:16`, `1:1`, `4:3`). If a virtual/cartoon IP appears alongside human actors, ask whether to render live-action + CG character or fully animated. Do not ask again if the user already specified them.

## 2. Discover Live Models & Check Credits

Always treat the live MCP tool outputs as the single source of truth; never hardcode model names, resolutions, durations, or prices.

1. Call `list_generation_models` (optional `modality`: `IMAGE` or `VIDEO`) to inspect live model codes, capabilities, supported resolutions, durations, and base pricing.
2. Call `get_account_credits` to inspect `availableCredits`, `frozenCredits`, `preferredPayer`, and `rechargeUrl`.
3. Canonicalize image K-resolution aliases before quoting and submitting: `1k/1K -> 1K`, `2k/2K -> 2K`, `4k/4K -> 4K`. Do not rewrite video `720p`/`1080p` values or invent unsupported options.

## 3. Quote and Obtain Approval Before Spending

1. Call `quote_image_generation` or `quote_video_generation` (pass `aspectRatio` for video when known) with the exact model code and intended options.
2. Inspect `estimatedCredits`, `currentAvailableCredits`, `minimumCreditCeiling`, and `confirmationRequired`.
3. Present `estimatedCredits` alongside `currentAvailableCredits` and ask the user for explicit approval (unless the user already approved a budget for this request).
4. If `currentAvailableCredits < estimatedCredits` (or a tool returns `code: "CREDIT_INSUFFICIENT"`), report the gap and `rechargeUrl` and stop—do not retry or initiate purchases.

## 4. Submit Safely With Idempotency & Credit Ceiling

1. Call `generate_image` or `generate_video` with:
   - a unique `idempotencyKey` (max 64 chars) per distinct generation intent;
   - `creditCeiling` set to at least the user-approved `minimumCreditCeiling`.
2. If the tool returns `code: "CREDIT_APPROVAL_REQUIRED"` (server-side safety gate), show `estimatedCredits`, `minimumCreditCeiling`, and `currentAvailableCredits` to the user and retry with the **same `idempotencyKey`** only after explicit approval.
3. If a submission suffers a network timeout or unknown outcome, check `list_generation_jobs` (valid filters: `type` such as `IMAGE_GENERATE` / `VIDEO_GENERATE`, `status` such as `PENDING` / `RUNNING` / `SUCCEEDED` / `FAILED`) or retry only with the **exact same `idempotencyKey`**. Never blindly resubmit with a fresh `idempotencyKey`.
4. Never combine `firstFrameAssetId`/`lastFrameAssetId` with `referenceAssetIds` in `generate_video`.

## 5. Poll to Terminal State and Deliver

1. Poll `get_generation_job` with the returned `job.id` until status reaches `SUCCEEDED`, `FAILED`, or `CANCELLED`.
2. When `SUCCEEDED`, present the generated media URLs/assets, key generation specs, and a link to continue editing in Pine Pix (`workspaceUrl`, or call `list_canvas_projects` to provide a direct `items[].canvasUrl`).
3. When `FAILED` or `CANCELLED`, report the exact failure reason without silently retrying.
