# Nzeruyanga-ai
An intelligent AI assistant platform by Nzeruyanga.

## Lite activation

1. Deploy this repository on Vercel.
2. In Vercel, add a server-side environment variable named `GEMINI_API_KEY`.
3. Redeploy the project after adding the variable.

The API key must not be added to this repository or to `index.html`. Lite uses
`gemini-2.5-flash-lite` through the `/api/chat` serverless endpoint.

## Run locally

1. Install the Vercel CLI and run `vercel dev` from the repository directory.
2. Add your `GEMINI_API_KEY` to a local `.env.local` file.

Do not use a static file server for local development: it cannot run the
`/api/chat` serverless endpoint. `.env.local` is excluded from Git.
