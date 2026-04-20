# Image Lens Pro - Sahil

## Overview

This workflow is an asynchronous packaging OCR error detection system built for a front-end review application. When a packaging image is submitted, the workflow immediately returns an execution ID so the client does not have to wait, then processes the image in the background using a dual-model AI approach (Gemini 3 Pro for initial detection, GPT-4o for catching missed errors). All detected errors are stored in Supabase, and the front-end can poll a separate endpoint with the execution ID to retrieve results once processing is complete. This design handles large, high-resolution packaging images without hitting timeout limits.

## How It Works

```
Webhook (POST with image) -> Generate Execution ID -> Return ID immediately (202) -> Gemini Pass 1 (OCR error detection) -> Parse results -> Merge with original image -> GPT-4o Pass 2 (find missed errors) -> Parse additional errors -> Merge all errors + dimensions -> Attach Execution ID -> Store in Supabase
```

```
Retrieval Webhook (GET with executionId) -> Query Supabase -> Return all errors for that execution
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Webhook\nReceive Image (POST)"] --> B["Generate\nExecution ID"]
    A --> C["Gemini 3 Pro\nOCR Error Detection"]
    A --> G
    B --> D["Respond 202\nReturn Execution ID"]
    C --> E["Code\nParse Gemini Output"]
    E --> F["Split Out\nIndividual Errors"]
    E --> H["Code\nExtract Dimensions"]
    E --> G["Merge with\nOriginal Image"]
    G --> I["GPT-4o\nPass 2 - Find Missed Errors"]
    I --> J["Code\nParse Additional Errors"]
    F --> K["Merge All\nErrors + Dimensions"]
    H --> L["Edit Fields\nFormat Dimensions"]
    L --> K
    J --> K
    K --> M["Code\nAttach Execution ID"]
    M --> N["Supabase\nInsert Error Rows"]

    O["Webhook\nRetrieve Results (GET)"] --> P["Supabase\nQuery by Execution ID"]
    P --> Q["Respond with\nAll Errors"]

    style A fill:#1B3A4B,color:#fff
    style C fill:#2C5F7C,color:#fff
    style I fill:#3D5A80,color:#fff
    style E fill:#4A6D7C,color:#fff
    style K fill:#4A5568,color:#fff
    style N fill:#274C36,color:#fff
    style O fill:#1B3A4B,color:#fff
```

### Workflow Steps

1. **Webhook (POST)** - Receives a packaging image as binary data from the front-end application.
2. **Generate Execution ID** - Creates a unique execution ID for tracking this analysis job.
3. **Immediate Response (202)** - Returns the execution ID and a retrieval URL to the client right away, so the front-end can show a "processing" state.
4. **Gemini Pass 1** - Gemini 3 Pro Preview analyzes the image for spelling errors, compound word issues, missing characters, OCR confusion, and grammar mistakes. Returns errors with coordinates, confidence levels, and panel zones.
5. **Parse Gemini Output** - Cleans the JSON response and extracts the errors array and image metadata.
6. **GPT-4o Pass 2** - Re-analyzes the image with knowledge of Pass 1 findings, specifically looking for additional errors (spacing, trademarks, formatting, consistency) that the first model missed.
7. **Parse Additional Errors** - Normalizes the GPT-4o findings into the same error format.
8. **Merge Results** - Combines errors from both passes along with image dimensions.
9. **Attach Execution ID** - Tags every error record with the execution ID for retrieval.
10. **Store in Supabase** - Inserts all error records into the Supabase ocr_table.
11. **Retrieval Endpoint** - A separate GET webhook queries Supabase by execution ID and returns all errors for that job.

## Nodes

| Node | Type |
|------|------|
| Webhook1 (POST) | Webhook (receive image) |
| Generate Execution ID | Code (create unique ID) |
| Return Execution ID | Respond to Webhook (202) |
| Zonal OCR (The Technician)1 | Google Gemini 3 Pro (Pass 1) |
| Code in JavaScript4 | Code (parse Gemini output) |
| Split Out | Split Out (individual errors) |
| Code in JavaScript | Code (extract dimensions) |
| Edit Fields | Set (format dimensions) |
| Merge3 | Merge (image + Gemini results) |
| Analyze image | OpenAI GPT-4o (Pass 2) |
| Code in JavaScript5 | Code (parse GPT-4o errors) |
| Merge2 | Merge (all errors + dimensions) |
| Add Execution ID to Errors | Code (tag with execution ID) |
| Create a row | Supabase (insert errors) |
| Webhook (GET) | Webhook (retrieve results) |
| Get a row | Supabase (query by execution ID) |
| Respond to Webhook | Respond to Webhook |

## Integrations

- **Google Gemini (3 Pro Preview)** - Primary OCR error detection with coordinate mapping
- **OpenAI (GPT-4o)** - Secondary error detection to catch what Gemini missed
- **Supabase** - Persistent storage for error results, queryable by execution ID

## Setup

1. Import `Image_Lens_Pro_sahil.json` into your n8n instance.
2. Configure credentials for Google Gemini (PaLM API), OpenAI, and Supabase.
3. Create the Supabase table `ocr_table` with columns: executionId, found_text, error_type, issue_description, correction, panel_zone, confidence, error_id, coordinates.
4. Update the retrieval URL in the "Return Execution ID" node to match your n8n instance domain.
5. Activate the workflow.
