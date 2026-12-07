# Agent Architecture: Automated LinkedIn Content & Image Generation Workflow

## Overview
This agent automates end-to-end social media content creation and publishing on LinkedIn using **n8n**. It leverages **Google Gemini** to generate structured post copy and image prompts, implements a **human-in-the-loop (HITL)** approval step via email, generates custom visuals via **Pollinations.ai**, and publishes the final post directly to a personal LinkedIn profile.

---

## Workflow Pipeline

### 1. Trigger & Input Preparation
* **Node:** `When clicking ‘Execute workflow’` (Manual Trigger)
  * Initiates the workflow execution on demand.
* **Node:** `Edit Fields`
  * Sets initial topic parameters, brand guidelines (e.g., Inspire Information Technology Centre, Rawalpindi), or input variables for the LLM.

### 2. AI Content & Prompt Generation
* **Node:** `Basic LLM Chain`
  * **Model:** `Google Gemini Chat Model`
  * **Output Parser:** `Structured Output Parser`
  * **Function:** Takes the topic inputs and generates a structured JSON payload containing two distinct fields:
    * `output.linkedin`: The formatted LinkedIn post caption.
    * `output.image_prompt`: A detailed visual prompt tailored for AI image generation.

### 3. Human-in-the-Loop (HITL) Approval
* **Node:** `Send message and wait for response`
  * **Operation:** Send and Wait for Response
  * **Function:** Pauses execution and sends the generated draft to a human reviewer. The workflow resumes only upon receiving approval (`data.approved: true`).

### 4. Dynamic Image Generation
* **Node:** `HTTP Request`
  * **Method:** `GET`
  * **Endpoint:**
    ```text
    https://pollinations.ai{{ encodeURIComponent(\$('Basic LLM Chain').item.json.output.image_prompt) }}?model=flux&seed={{ Math.floor(Math.random() * 1000000) }}
    ```
  * **Authentication:** None
  * **Output:** Returns a binary JPEG image (`data`) generated using the `flux` model with a randomized seed to ensure unique visuals.

### 5. Social Media Publishing
* **Node:** `Create a post` (LinkedIn)
  * **Resource / Operation:** `Post` -> `Create`
  * **Post As:** `Person` (Rahmat Ullah)
  * **Text:** `{{ $('Basic LLM Chain').item.json.output.linkedin }}`
  * **Media Category:** `Image` (mapped from the binary `data` output of the HTTP Request node)
  * **Output:** Returns the published LinkedIn post URN (e.g., `urn:li:share:...`).

---

## Key Dependencies & Integrations
* **Orchestration:** n8n (Self-hosted on `localhost:5678`)
* **LLM Provider:** Google Gemini API
* **Image Generation API:** Pollinations.ai (`flux` model)
* **Notification/Approval Channel:** Email / Messaging integration via n8n Wait node
* **Publishing Platform:** LinkedIn OAuth2 API

---

## Error Handling & Guardrails
* **Approval Gate:** Prevents unreviewed AI text or hallucinated claims from being published publicly by requiring explicit `approved: true` confirmation.
* **URL Encoding:** Uses `encodeURIComponent()` on the image prompt to prevent malformed HTTP requests caused by spaces or special characters.
* **Structured Parsing:** Enforces strict JSON schema compliance via the `Structured Output Parser` so downstream expressions (`output.linkedin` and `output.image_prompt`) never break.
