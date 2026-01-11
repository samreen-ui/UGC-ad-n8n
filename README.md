# AI UGC Video Ad Generator

## Overview
This n8n workflow automates the end-to-end production of User Generated Content (UGC) style video advertisements. By entering product details and reference images into a Google Sheet, the system coordinates multiple AI models to generate realistic, high-conversion video creatives with minimal manual effort.

The workflow integrates **Kie.AI** for video generation (Veo 3.1, Sora 2) and image editing (NanoBanana), along with **OpenRouter** and **OpenAI** for scriptwriting, prompt generation, and visual analysis.

---

## Features

### Google Sheets as CMS
Use a single spreadsheet to manage the production queue, prompts, model selection, and generation status.

### Multi-Model Video Generation
Select the generation pipeline directly from the **Model** column:
- **Veo 3.1**: Direct text-to-video generation for fast turnaround.
- **NanoBanana + Veo 3.1**: Hybrid pipeline that places the product in a human hand using AI image editing, analyzes the scene, and animates it into a video.
- **Sora 2**: High-fidelity image-to-video generation optimized for realism and physics.

### Intelligent Script and Prompt Generation
AI agents generate natural, influencer-style scripts and visual prompts based on the provided Ideal Customer Profile (ICP) and product features.

### Asynchronous Processing
Built-in wait-and-check loops handle long-running video generation jobs reliably.

### Vision-Based Prompt Alignment
Intermediate images are analyzed using vision models to ensure the final video prompt precisely matches the generated scene.

---

## Prerequisites

To run this workflow, you will need:

- **n8n** (Self-hosted or Cloud, version 1.0 or higher recommended)
- **Kie.AI API Key** (for Veo 3.1, Sora 2, NanoBanana)
- **OpenAI API Key** (for GPT-4o with vision capabilities)
- **OpenRouter API Key** (used for LLM-based script and prompt generation; default model: GPT-5-mini)
- **Google Cloud OAuth2 Credentials** (for Google Sheets read/write access)

---

## Setup Guide

### 1. Google Sheet Configuration
The workflow requires a specific Google Sheet structure to function correctly.

Required columns:
- **No**: Unique identifier
- **Product**: Product name
- **Product Photo**: Public URL of the product image
- **ICP**: Ideal Customer Profile description
- **Product Features**: Key features to highlight
- **Video Setting**: Scene or environment (e.g., Kitchen, Gym)
- **Model**: One of `Veo 3.1`, `Nano + Veo 3.1`, or `Sora 2`
- **Status**: Set to `Ready` to trigger the workflow
- **Finished Video**: Final video URL (auto-filled by the workflow)

Use the provided Google Sheet template from the repository to avoid schema issues.

---

### 2. Import the Workflow
1. Download `workflow.json` from this repository.
2. Open the n8n dashboard.
3. Click **Add Workflow** → **Import from File**.
4. Select the downloaded JSON file.

---

### 3. Configure Credentials
Update credentials in the following nodes:

- **Google Sheets Nodes**  
  Connect your Google account with appropriate Drive and Sheets permissions.

- **HTTP Request Nodes (Kie.AI)**  
  Add your API key using header authentication:
