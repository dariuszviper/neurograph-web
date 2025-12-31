# NeuroGraph Web

A visual node-based editor for generative AI workflows, built with Next.js, React Flow, and serverless integrations (Runware, Google Gemini).

## Prerequisites
- Docker & Docker Compose OR Node.js 18+

## Running Locally

### Option A: Docker (Recommended)
1. **Start**:
   ```bash
   docker-compose up --build
   ```
2. **Access**:
   - Frontend: [http://localhost:3000](http://localhost:3000)

### Option B: Local Node.js
1. Go to `frontend`: `cd frontend`
2. Install: `npm install`
3. Run: `npm run dev`

## Environment Variables
To enable API integrations, create a `.env.local` file in the `frontend` directory:

```bash
# Runware (Image Generation)
RUNWARE_API_KEY=your_key_here

# Google Gemini (Text/LLM)
GOOGLE_API_KEY=your_key_here
```

## Project Structure
- **/frontend**: Next.js application containing both UI (React Flow) and API Routes (`/app/api`).
- **docker-compose.yml**: Simplified setup for running the frontend container.

## Features
- **Visual Graph Editor**: React Flow powered canvas.
- **Node Types**: Prompt, Image Loader, LLM Processor, LLM Image Gen.
- **Integrations**: Runware (Mock/Real), Google Gemini (Mock/Real).
- **Shortcuts**: Deletion, Copy/Paste, Multi-selection.

## Deployment
Ready for deployment on Vercel or any platform supporting Next.js (Edge/Serverless).
