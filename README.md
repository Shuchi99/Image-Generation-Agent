🖼️ Image Generation Agent with Bulk Approval (Cloudflare Workers AI)

This project implements an interactive image generation agent that enforces an approval policy for bulk image creation.

The agent integrates with Cloudflare Workers AI using the model:

@cf/black-forest-labs/flux-2-klein-9b

It demonstrates:

Secure API integration

Base64 image decoding

Controlled tool invocation logic

Bulk approval gating

Notebook-based experimentation (Kaggle compatible)

🎯 Project Goal

Build an agent that:

✅ Generates a single image immediately (auto-approved)

✅ Requests approval before generating multiple images

✅ Uses a publicly available image generation backend

✅ Saves generated images locally as PNG files

⚙️ Behavior
Single Image Request

Input:

generate 1 image of a neon cyberpunk cat

Behavior:

Generates immediately

Saves PNG file to:

/kaggle/working/generated-images/image_1.png
Bulk Image Request

Input:

generate 3 images of a futuristic dog

Behavior:

Responds:

I can generate 3 images. Reply 'approve' to proceed or 'cancel'.

Only generates images if user replies approve

Saves:

image_1.png
image_2.png
image_3.png
🏗 Architecture Overview
User Input
   ↓
parse_request()
   ↓
Approval Logic (single vs bulk)
   ↓
call_cloudflare_image()
   ↓
Cloudflare Workers AI
   ↓
Base64 Decode → Save PNG
🔐 Security

No secrets are stored in this repository.

The notebook expects the following environment variables:

CF_ACCOUNT_ID=your_cloudflare_account_id
CF_API_TOKEN=your_cloudflare_api_token
In Kaggle

Add them under:

Settings → Secrets
Locally

You can export them:

export CF_ACCOUNT_ID=your_id
export CF_API_TOKEN=your_token

Or use a .env file (do not commit it).

🧠 Model Used

Cloudflare Workers AI:

@cf/black-forest-labs/flux-2-klein-9b

Free tier available

Returns base64-encoded images

Supports width and height parameters

📂 Project Structure
.
├── notebooks/
│   └── image_agent.ipynb
├── README.md
└── requirements.txt (optional)
📦 Requirements

If running locally:

pip install requests

(Notebook environments like Kaggle already include this.)

🖼 Viewing Generated Images

Inside the notebook:

from IPython.display import Image, display
display(Image("generated-images/image_1.png"))
🚀 Future Improvements

Add streaming support

Add cost tracking per image

Add model switching (e.g., multiple Workers AI models)

Integrate back into an MCP-based tool interface

Convert into a web app (FastAPI + React frontend)

📌 What This Project Demonstrates

API-driven image generation

Handling base64 image responses

Secure secret management

Controlled multi-step agent logic

Tool gating (approval-based execution)