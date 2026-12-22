# Integrations Module

Access third-party services via `base44.integrations`.

## Types of Integrations

1. **Core/Built-in**: AI, email, file uploads (available by default)
2. **Catalog integrations**: Pre-built connectors from Base44 catalog
3. **Custom integrations**: Your own OpenAPI-based integrations

## Accessing Integrations

```javascript
// Core integrations
base44.integrations.Core.FunctionName(params)

// Custom integrations
base44.integrations.custom.call(slug, operationId, params)
```

## Core Integrations

### InvokeLLM (AI Text Generation)

Generate text or structured JSON data using AI models.

```javascript
// Basic prompt - returns string
const response = await base44.integrations.Core.InvokeLLM({
  prompt: "Summarize this text: ..."
});

// With internet context (uses Google Search, Maps, News)
const response = await base44.integrations.Core.InvokeLLM({
  prompt: "What's the current weather in NYC?",
  add_context_from_internet: true
});

// Structured JSON response - returns object
const response = await base44.integrations.Core.InvokeLLM({
  prompt: "Analyze the sentiment of: 'Great product but slow shipping'",
  response_json_schema: {
    type: "object",
    properties: {
      sentiment: { type: "string", enum: ["positive", "negative", "mixed"] },
      score: { type: "number", description: "Score from 1-10" },
      key_points: { type: "array", items: { type: "string" } }
    }
  }
});
// Returns: { sentiment: "mixed", score: 7, key_points: ["great product", "slow shipping"] }

// With file attachments (uploaded via UploadFile)
const response = await base44.integrations.Core.InvokeLLM({
  prompt: "Describe what's in this image",
  file_urls: ["https://...uploaded_image.png"]
});
```

**Parameters:**
- `prompt` (string, required): The prompt text to send to the model
- `model` (string, optional): Override the app-level model setting for this call. One of: `gemini_3_8_flash`, `gpt_6_luna`, `claude-sonnet-5`, `claude_opus_5_5`, `gpt_6_sol`, `gpt_6_astra`, `claude_fable_5_1`, `glm_5_2`, `claude_fable_5_2`, `gpt_6_2_sol`, `gpt_6_2_astra`, `gpt_6_3_astra`, `gemini_3_1_pro`, `gpt_5_4`, `claude_sonnet_4_6`, `claude_opus_4_6`, `claude_opus_4_7`, `claude_opus_4_8`, `claude_opus_5`, `gpt_5_6_terra`, `gpt_5_6_sol`, `gpt_5_6_luna`
- `add_context_from_internet` (boolean, optional): If true, uses Google Search/Maps/News for real-time context. Default `false`
- `response_json_schema` (object, optional): JSON schema for structured output
- `file_urls` (string[], optional): URLs of uploaded files for context. Don't use together with `add_context_from_internet`

> `InvokeLLM` is a **single call with no tools**. Don't chain it to simulate an agent loop — for a tool-using agent, build a **code agent** on the AI gateway. See [ai-gateway.md](ai-gateway.md).

### GenerateImage

Create AI-generated images from text prompts, optionally using existing images as references.

```javascript
const { url } = await base44.integrations.Core.GenerateImage({
  prompt: "A serene mountain landscape with a lake"
});
console.log(url); // https://...generated_image.png
```

```javascript
// Edit/reference existing images
const { url } = await base44.integrations.Core.GenerateImage({
  prompt: "Make the sky look like sunset",
  existing_image_urls: ["https://...original_image.png"]
});
```

**Parameters:**
- `prompt` (string, required): Description of the image. When passing `existing_image_urls`, describe what to do with the reference images instead
- `existing_image_urls` (string[], optional): URLs of images to use as references (edit, style match, visual context). Unreadable images are skipped; if none can be read, the request fails

### SendEmail

Send emails to registered users of your app. To email anyone else, the app needs a paid plan and a connected custom domain.

```javascript
await base44.integrations.Core.SendEmail({
  to: "user@example.com",
  subject: "Welcome!",
  html: "<h1>Hello</h1><p>Welcome to our app.</p>",
  text: "Hello! Welcome to our app.",
  from_name: "My App"  // optional, defaults to app name
});
```

```javascript
// With attachments
await base44.integrations.Core.SendEmail({
  to: "user@example.com",
  subject: "Your invoice",
  text: "Your invoice is attached.",
  attachments: [
    { filename: "invoice.pdf", file_url: uploadedFileUrl },
    { filename: "chart.png", content: base64PngString },
  ],
});
```

**Parameters:**
- `to` (string, required): Recipient email address
- `subject` (string, required): Email subject line
- `body` (string, optional): HTML email body. Same as `html` — set one or the other, not both
- `html` (string, optional): HTML email body. Same as `body` — set one or the other, not both
- `text` (string, optional): Plain-text body. Alone, sends plain-text only; combined with `body`/`html`, sends both so the recipient's mail client picks the one it prefers (keep them saying the same thing)
- `from_name` (string, optional): Sender name displayed to recipient (defaults to the app's name)
- `attachments` (`EmailAttachment[]`, optional): Up to 5 files, up to 5 MB each and 10 MB total. Each needs `filename` and exactly one of `file_url` (a file your app already uploaded, e.g. via `UploadFile`/`UploadPrivateFile`) or `content` (base64-encoded contents for a file your code generated). Supported `filename` extensions: `csv`, `docx`, `gif`, `ics`, `jpeg`, `jpg`, `md`, `pdf`, `png`, `txt`, `webp`, `xlsx`

Set at least one of `body`, `html`, or `text`.

**Limitations:**
- 1 credit per email (2 credits with custom domain)

### UploadFile (Public)

Upload files to public storage. `UploadPublicFile` is the same function under a more explicit name — both work identically.

```javascript
const fileInput = document.querySelector('input[type="file"]');
const { file_url } = await base44.integrations.Core.UploadFile({
  file: fileInput.files[0]
});
console.log(file_url); // https://...uploaded_file.pdf
```

Anyone with the URL can open the file, even if the bucket's rules restrict listing.

**Parameters:**
- `file` (`File`, required): The file to upload
- `bucket` (string, optional): Bucket name (1–100 letters, digits, or underscores). Omit to use the default bucket. *Developer preview — requires [file buckets](#file-buckets-developer-preview) to be enabled*
- `data` (object, optional): JSON metadata for the file, up to 16,384 bytes and 8 levels deep. Bucket rules can use top-level keys. *Developer preview*

**Returns:** `{ file_url, file_id? }` — `file_id` is a stable ID to store on a record's file field, absent for guest uploads and when file buckets are disabled.

```javascript
// Store a public product photo in a bucket
const photo = await base44.integrations.Core.UploadPublicFile({
  file,
  bucket: "Products",
  data: { sku: "SKU-1" },
});
```

### UploadPrivateFile

Upload files to private storage that requires a signed URL to access.

```javascript
const { file_uri } = await base44.integrations.Core.UploadPrivateFile({
  file: fileInput.files[0]
});
console.log(file_uri); // "private/user123/document.pdf"

// Create a signed URL to access the file
const { signed_url } = await base44.integrations.Core.CreateFileSignedUrl({
  file_uri,
  expires_in: 3600  // URL expires in 1 hour (default: 300 seconds)
});
console.log(signed_url); // Temporary URL to access the private file
```

**Parameters:**
- `file` (`File`, required): The file to upload
- `bucket` (string, optional): Bucket name. Omit to use the default bucket. The bucket's rules control direct file access and can check metadata (e.g. `data.team`). *Developer preview*
- `data` (object, optional): JSON metadata, up to 16,384 bytes and 8 levels deep. *Developer preview*

**Returns:** `{ file_uri, file_id? }`. Store the stable `file_id` in a record's file field when available — the ID survives visibility changes, and readers of that field can open the file through the record's `_file_links` (see [entities.md](entities.md#file-links-_file_links)). For direct access, pass the file ID or storage URI to `CreateFileSignedUrl()`.

```javascript
// Attach a receipt to an expense
const upload = await base44.integrations.Core.UploadPrivateFile({
  file,
  bucket: "Receipts",
  data: { category: "travel" },
});
await base44.entities.Expense.update(expenseId, {
  receipt: upload.file_id ?? upload.file_uri,
});
```

### CreateFileSignedUrl

Generate temporary access links for private files. Pass the result of `UploadPrivateFile()` directly, or supply a `file_uri` and/or `file_id` from `ListFiles()`. With file buckets enabled, the server uses `file_id` whenever present and checks the bucket's read rule — a failed ID lookup or permission check never falls back to the URI. With file buckets disabled, the server uses `file_uri` and ignores the ID.

```javascript
const { signed_url } = await base44.integrations.Core.CreateFileSignedUrl({
  file_uri: "private/user123/document.pdf",
  expires_in: 1800  // 30 minutes
});
```

```javascript
// Sign a private file by ID with file buckets enabled
const { signed_url } = await base44.integrations.Core.CreateFileSignedUrl({
  file_id: "6b280d6c454c3030b44780bf",
});
```

**Parameters:** supply at least one of `file_uri`/`file_id`.
- `file_uri` (string, optional): URI from `UploadPrivateFile()` or `ListFiles()`
- `file_id` (string, optional): Stable ID of the private file. Takes precedence over `file_uri` when file buckets are enabled. *Developer preview*
- `expires_in` (number, optional): Expiration time in seconds, from 60 to 3600 (default: 300)

**Throws:** `file_buckets_not_enabled` (only an ID was supplied and the app requires a file URI), `invalid_inputs`, `file_not_found`, `file_bucket_access_denied`, `private_file_check_unavailable`, `file_record_unavailable`, `file_bucket_unavailable`, `storage_unavailable`.

### File Buckets (Developer Preview)

File buckets are an alpha feature — organize uploads into named buckets with JSON metadata, list and page through a bucket's files, update a file's metadata, delete files, and get stable `file_id`s that survive visibility changes and can be linked from entity records (see [entities.md](entities.md#file-links-_file_links)). Requires file buckets to be enabled for the app.

#### ListFiles

Lists files the current user can read in a named bucket, newest first.

```javascript
let cursor;
do {
  const page = await base44.integrations.Core.ListFiles({
    bucket: "Receipts",
    limit: 50,
    cursor,
  });
  for (const file of page.files) {
    console.log(file.file_id, file.name);
  }
  cursor = page.next_cursor ?? undefined;
} while (cursor);
```

**Parameters:**
- `bucket` (string, required): Name of the bucket to list
- `limit` (number, optional): Max files to return, 1–200 (default: 100)
- `cursor` (string, optional): `next_cursor` from the previous page (same bucket, account, and current user)

**Returns:** `{ files: FileItem[], next_cursor: string | null }`.

**Throws:** `file_buckets_not_enabled`, `invalid_inputs`, `invalid_cursor`, `file_bucket_unavailable`, `file_record_unavailable`.

#### UpdateFile

Replaces a file's metadata. The bucket's update rule must allow both the old and new metadata. Pass the entire object to keep existing keys, or `{}` to clear all metadata. The file ID, contents, bucket, and visibility stay the same.

```javascript
// Keep the current metadata and mark a receipt as paid
const core = base44.integrations.Core;
const { files } = await core.ListFiles({ bucket: "Receipts", limit: 1 });
const receipt = files[0];
if (receipt) {
  await core.UpdateFile({
    file_id: receipt.file_id,
    data: { ...receipt.data, paid: true },
  });
}
```

**Parameters:**
- `file_id` (string, required): Stable ID returned by an upload or `ListFiles()`
- `data` (object, required): Replacement metadata, up to 16,384 bytes and 8 levels deep

**Returns:** `{ file_id, updated: true }`.

**Throws:** `file_buckets_not_enabled`, `file_bucket_access_denied`, `file_not_found`, `file_bucket_unavailable`, `file_record_unavailable`, `invalid_inputs`, `file_changed` (the file changed during the update — refresh and retry).

#### DeleteFile

Permanently deletes a file and its stored metadata. This leaves any references in entity records and user profiles untouched — remove those references first to avoid broken attachments.

```javascript
const { deleted } = await base44.integrations.Core.DeleteFile({ file_id: fileId });
```

**Parameters:**
- `file_id` (string, required): ID of the file to delete

**Returns:** `{ file_id, deleted: true }`.

**Throws:** `file_buckets_not_enabled`, `file_bucket_access_denied`, `file_not_found`, `file_bucket_unavailable`, `file_record_unavailable`, `invalid_inputs`, `file_switch_in_progress` (refresh and retry), `file_storage_step_failed`.

#### SetFilesVisibility

Makes up to 20 of the app's public files private in one call. **Requires service role authentication** — call it on `base44.asServiceRole.integrations.Core` from a backend function.

Use this when files were stored with `UploadFile()` but should not be public (e.g. documents app users uploaded). Each file moves to private storage and its public copy is deleted, so its old URL stops working — use the returned `file_uri` with `CreateFileSignedUrl()` to grant access. Records that still hold the old URL aren't updated automatically; save the new `file_uri` in their place. Each file gets its own result — a file that can't be moved doesn't stop the others, and its result has an `error` instead of `file_uri`. Calling again with an already-moved URL is safe.

```javascript
const { results } = await base44.asServiceRole.integrations.Core.SetFilesVisibility({
  file_urls: documents.map((doc) => doc.file_url),
  visibility: "private",
});

for (const [i, result] of results.entries()) {
  if (result.error) {
    console.error(`Couldn't move ${result.file_url}: ${result.error.message}`);
    continue;
  }
  await base44.asServiceRole.entities.Document.update(documents[i].id, {
    file_url: null,
    file_uri: result.file_uri,
  });
}
```

**Parameters:**
- `file_urls` (string[], required): URLs of the app's public files to change, 1–20 entries
- `visibility` (`"private"`, required): Only `"private"` is supported

**Returns:** `{ results: [{ file_url, file_uri: string | null, error: { code, message } | null }] }` — `error.code` is one of `unsupported_file` (not a public file this app stores with Base44), `file_too_large` (over 40 MB — re-upload with `UploadPrivateFile()` instead), `move_failed` (retry by sending the same URL again).

**Throws:** `service_role_required`, `qa_not_checked` (the call came from a Tester QA check, which doesn't make files private).

### ExtractDataFromUploadedFile

Extract structured data from uploaded files using AI.

```javascript
// First upload the file
const { file_url } = await base44.integrations.Core.UploadFile({ file });

// Then extract structured data
const result = await base44.integrations.Core.ExtractDataFromUploadedFile({
  file_url,
  json_schema: {
    type: "object",
    properties: {
      invoice_number: { type: "string" },
      total_amount: { type: "number" },
      date: { type: "string" },
      vendor_name: { type: "string" }
    }
  }
});
console.log(result); // { invoice_number: "INV-12345", total_amount: 1250.00, ... }
```

## Custom Integrations

Custom integrations allow workspace administrators to connect any external API by importing an OpenAPI specification. Use `base44.integrations.custom.call()` to invoke them.

### Syntax

```javascript
const response = await base44.integrations.custom.call(
  slug,        // Integration identifier (set by admin)
  operationId, // Endpoint in "method:path" format (e.g. "get:/contacts", "post:/repos/{owner}/{repo}/issues")
  params       // Optional: payload, pathParams, queryParams
);
```

### Examples

```javascript
// GET request with query params
const response = await base44.integrations.custom.call(
  "my-crm",
  "get:/contacts",
  { queryParams: { limit: 10, status: "active" } }
);

// POST request with body
const response = await base44.integrations.custom.call(
  "my-crm",
  "post:/contacts",
  { payload: { name: "John Doe", email: "john@example.com" } }
);

// Request with path parameters
const response = await base44.integrations.custom.call(
  "github",
  "post:/repos/{owner}/{repo}/issues",
  {
    pathParams: { owner: "myorg", repo: "myrepo" },
    payload: { title: "Bug report", body: "Something is broken" }
  }
);
```

### Response Structure

```javascript
{
  success: true,      // Whether external API returned 2xx
  status_code: 200,   // HTTP status code
  data: { ... }       // Response from external API
}
```

### Errors

`call()` throws:
- A plain `Error` if `slug` is missing/empty, or if `operationId` is missing/empty.
- A `Base44Error` (404) if the integration or operation isn't found.
- A `Base44Error` (502) if the external API call fails.
- A `Base44Error` (504) if the request times out.

## Requirements

- **Core integrations**: Available on all plans
- **Catalog/Custom integrations**: Require Builder plan or higher

## Authentication Modes

- **Anonymous or user authentication** (`base44.integrations`): methods run with the current user's permissions (or anonymously, where the app allows it).
- **Service role authentication** (`base44.asServiceRole.integrations`): methods run with the service role, for backend code that needs elevated permissions.

## Type Definitions

### Core Integration Parameters

```typescript
/** Parameters for the InvokeLLM function. */
interface InvokeLLMParams {
  /** The prompt text to send to the model. */
  prompt: string;
  /** Optional model override for this call (app-level model setting is used otherwise). */
  model?: 'gemini_3_8_flash' | 'gpt_6_luna' | 'claude-sonnet-5' | 'claude_opus_5_5' | 'gpt_6_sol' | 'gpt_6_astra' | 'claude_fable_5_1' | 'glm_5_2' | 'claude_fable_5_2' | 'gpt_6_2_sol' | 'gpt_6_2_astra' | 'gpt_6_3_astra' | 'gemini_3_1_pro' | 'gpt_5_4' | 'claude_sonnet_4_6' | 'claude_opus_4_6' | 'claude_opus_4_7' | 'claude_opus_4_8' | 'claude_opus_5' | 'gpt_5_6_terra' | 'gpt_5_6_sol' | 'gpt_5_6_luna';
  /** If true, uses Google Search/Maps/News for real-time context. Default false. */
  add_context_from_internet?: boolean;
  /** JSON schema for structured output. If provided, returns object instead of string. */
  response_json_schema?: object;
  /** File URLs (from UploadFile) to provide as context. Don't combine with add_context_from_internet. */
  file_urls?: string[];
}

/** Parameters for the GenerateImage function. */
interface GenerateImageParams {
  /** Description of the image to generate (or of the edit, when existing_image_urls is set). */
  prompt: string;
  /** Reference image URLs, for edits/style/visual context. Unreadable images are skipped. */
  existing_image_urls?: string[];
}

/** Result from GenerateImage. */
interface GenerateImageResult {
  /** URL of the generated image. */
  url: string;
}

/** Parameters for the UploadFile function (public upload). Same shape for UploadPrivateFile. */
interface UploadFileParams {
  /** The file object to upload. */
  file: File;
  /** Bucket name, 1-100 letters/digits/underscores. Omit for the default bucket. @alpha Developer preview. */
  bucket?: string;
  /** JSON metadata, up to 16,384 bytes and 8 levels deep. Bucket rules can use top-level keys. @alpha Developer preview. */
  data?: Record<string, unknown>;
}

/** Result from UploadFile. */
interface UploadFileResult {
  /** Public URL. Anyone with this URL can open the file. */
  file_url: string;
  /** Stable ID to store in a record's file field. Absent for guest uploads and when file buckets are disabled. @alpha Developer preview. */
  file_id?: string;
}

/** A file to attach to an email. */
interface EmailAttachment {
  /** Shown filename, including extension. Supported: csv, docx, gif, ics, jpeg, jpg, md, pdf, png, txt, webp, xlsx. */
  filename: string;
  /** A file your app already uploaded (e.g. UploadFile's file_url or UploadPrivateFile's file_uri). */
  file_url?: string;
  /** Base64-encoded contents, for a file your code generated. */
  content?: string;
}

/** Parameters for the SendEmail function. Set at least one of body, html, or text. */
interface SendEmailParams {
  /** Recipient email address. */
  to: string;
  /** Email subject line. */
  subject: string;
  /** HTML email body. Same as html — set one or the other, not both. */
  body?: string;
  /** HTML email body. Same as body — set one or the other, not both. */
  html?: string;
  /** Plain-text body. Alone, sends plain-text only; with body/html, sends both. */
  text?: string;
  /** Sender name (defaults to app name). */
  from_name?: string;
  /** Up to 5 files, up to 5 MB each / 10 MB total. */
  attachments?: EmailAttachment[];
}

/** Parameters for ExtractDataFromUploadedFile. */
interface ExtractDataFromUploadedFileParams {
  /** URL of the uploaded file. */
  file_url: string;
  /** JSON schema defining fields to extract. */
  json_schema: object;
}

/** Parameters for UploadPrivateFile. */
interface UploadPrivateFileParams {
  /** The file object to upload. */
  file: File;
  /** Bucket name. Omit for the default bucket. @alpha Developer preview. */
  bucket?: string;
  /** JSON metadata, up to 16,384 bytes and 8 levels deep. @alpha Developer preview. */
  data?: Record<string, unknown>;
}

/** Result from UploadPrivateFile. */
interface UploadPrivateFileResult {
  /** URI of the private file (used for signed URLs). */
  file_uri: string;
  /** Stable ID to store in a record's file field. Absent for guest uploads and when file buckets are disabled. @alpha Developer preview. */
  file_id?: string;
}

/** Parameters for CreateFileSignedUrl. Supply at least one of file_uri/file_id. */
interface CreateFileSignedUrlParams {
  /** URI of the uploaded private file. */
  file_uri?: string;
  /** Stable ID of the private file. Takes precedence over file_uri when file buckets are enabled. @alpha Developer preview. */
  file_id?: string;
  /** Expiration time in seconds, from 60 to 3600 (default: 300). */
  expires_in?: number;
}

/** Result from CreateFileSignedUrl. */
interface CreateFileSignedUrlResult {
  /** Temporary signed URL to access the file. */
  signed_url: string;
}

/**
 * A file returned by ListFiles().
 * @alpha Developer preview. Requires file buckets to be enabled for the app.
 */
interface FileItem {
  /** Stable ID for file operations and record attachments. */
  file_id: string;
  /** Current storage URI. Changing visibility can change this URI. */
  file_uri: string;
  /** Name of the file's bucket. */
  bucket: string;
  name: string;
  /** File size in bytes. */
  size: number;
  /** MIME type of the file, such as "application/pdf". */
  content_type: string;
  created_date: string;
  /** App user ID of the uploader, or null if the upload has no associated user. */
  created_by_id: string | null;
  /** JSON metadata stored with the file. */
  data: Record<string, unknown>;
  visibility: "private" | "public";
  /** Folder label, or null if the file has no folder. */
  folder: string | null;
  /** Public URL of the file. Only set when visibility is "public". */
  file_url?: string;
}

/** Parameters for listing files in a bucket. @alpha Developer preview. */
interface ListFilesParams {
  bucket: string;
  /** 1 to 200. Defaults to 100. */
  limit?: number;
  /** next_cursor from the previous page, for the same bucket, account, and current user. */
  cursor?: string;
}

/** One page of files in a bucket. @alpha Developer preview. */
interface ListFilesResult {
  files: FileItem[];
  next_cursor: string | null;
}

/** Parameters for replacing a file's metadata. @alpha Developer preview. */
interface UpdateFileParams {
  file_id: string;
  /** Replacement metadata, up to 16,384 bytes and 8 levels deep. Pass {} to clear it. */
  data: Record<string, unknown>;
}

/** Confirmation of a metadata update. @alpha Developer preview. */
interface UpdateFileResult {
  file_id: string;
  updated: true;
}

/** Parameters for deleting a file. @alpha Developer preview. */
interface DeleteFileParams {
  file_id: string;
}

/** Confirmation of a file deletion. @alpha Developer preview. */
interface DeleteFileResult {
  file_id: string;
  deleted: true;
}

/** Parameters for the SetFilesVisibility function. Service role only. */
interface SetFilesVisibilityParams {
  /** URLs of the app's public files to change, as UploadFile() returned them. 1 to 20 URLs. */
  file_urls: string[];
  /** Only 'private' is supported. */
  visibility: "private";
}

/** Why SetFilesVisibility couldn't move a file. */
interface SetFilesVisibilityError {
  code: "unsupported_file" | "file_too_large" | "move_failed";
  /** A readable explanation. Branch on code, not on this text. */
  message: string;
}

/** The outcome for one file sent to SetFilesVisibility. */
interface SetFilesVisibilityFileResult {
  file_url: string;
  /** URI in private storage, for CreateFileSignedUrl(). null when the file couldn't be moved. */
  file_uri: string | null;
  error: SetFilesVisibilityError | null;
}

interface SetFilesVisibilityResult {
  /** One result per URL sent, in the same order. */
  results: SetFilesVisibilityFileResult[];
}
```

### CoreIntegrations

```typescript
/** Core package containing built-in Base44 integration functions. */
interface CoreIntegrations {
  InvokeLLM(params: InvokeLLMParams): Promise<string | object>;
  GenerateImage(params: GenerateImageParams): Promise<GenerateImageResult>;
  /** Alias of UploadPublicFile. */
  UploadFile(params: UploadFileParams): Promise<UploadFileResult>;
  UploadPublicFile(params: UploadFileParams): Promise<UploadFileResult>;
  SendEmail(params: SendEmailParams): Promise<any>;
  ExtractDataFromUploadedFile(params: ExtractDataFromUploadedFileParams): Promise<object>;
  UploadPrivateFile(params: UploadPrivateFileParams): Promise<UploadPrivateFileResult>;
  CreateFileSignedUrl(params: CreateFileSignedUrlParams): Promise<CreateFileSignedUrlResult>;
  /** @alpha Developer preview. Requires file buckets to be enabled for the app. */
  UpdateFile(params: UpdateFileParams): Promise<UpdateFileResult>;
  /** @alpha Developer preview. Requires file buckets to be enabled for the app. */
  DeleteFile(params: DeleteFileParams): Promise<DeleteFileResult>;
  /** @alpha Developer preview. Requires file buckets to be enabled for the app. */
  ListFiles(params: ListFilesParams): Promise<ListFilesResult>;
  /** Service role only (base44.asServiceRole.integrations.Core). */
  SetFilesVisibility(params: SetFilesVisibilityParams): Promise<SetFilesVisibilityResult>;
}
```

### Custom Integrations

```typescript
/** Parameters for calling a custom integration method. */
interface CustomIntegrationCallParams {
  /** Request body payload. */
  payload?: Record<string, any>;
  /** Path parameters to substitute in the URL. For example, { owner: "user", repo: "repo" }. */
  pathParams?: Record<string, string>;
  /** Query string parameters. */
  queryParams?: Record<string, any>;
}

/** Response from a custom integration call. */
interface CustomIntegrationCallResponse {
  /** Whether the external API returned a 2xx status code. */
  success: boolean;
  /** The HTTP status code from the external API. */
  status_code: number;
  /** The response data from the external API. */
  data: any;
}

/** Module for calling custom pre-configured API integrations. */
interface CustomIntegrationsModule {
  /**
   * Call a custom integration method.
   * @param slug - The integration's unique identifier (set by workspace admin).
   * @param operationId - The endpoint in "method:path" format (e.g. "get:/contacts", "post:/users/{id}").
   * @param params - Optional payload, pathParams, queryParams.
   * @throws {Error} If slug is not provided.
   * @throws {Error} If operationId is not provided.
   * @throws {Base44Error} If the integration or operation is not found (404).
   * @throws {Base44Error} If the external API call fails (502).
   * @throws {Base44Error} If the request times out (504).
   */
  call(slug: string, operationId: string, params?: CustomIntegrationCallParams): Promise<CustomIntegrationCallResponse>;
}
```

### IntegrationsModule

```typescript
/** Integrations module for calling integration methods. */
type IntegrationsModule = {
  /** Core package with built-in integrations. */
  Core: CoreIntegrations;
  /** Custom integrations module. */
  custom: CustomIntegrationsModule;
  /** Additional integration packages (dynamic). */
  [packageName: string]: any;
};
```
