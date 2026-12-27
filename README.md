<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="Vivek Sah. I build AI tools where being wrong is expensive." src="assets/banner-light.png" width="100%">
</picture>

I'm an IIT Madras BS student in Patna. I build document systems that cite the page they learned from, and a music player that stays inside its licences. Both are live, and both run on free infrastructure.

## Selected work

### DocuMind
Ask a PDF a question, get the passage and the page it came from.

`PyMuPDF` `sentence-transformers` `FAISS` `FastAPI` `Groq` `Gemini`

Retrieval from first principles, no LangChain: chunking, embeddings, an int64 FAISS id map, and an answer path that says so when the document does not cover the question.

[documindapp.onrender.com](https://documindapp.onrender.com) · [source](https://github.com/vivek-sah23/DocuMind-AI-Document-Intelligence)

### SonicFlow
A player for my own library. Files I own play full length, stay in the browser and never leave the device. The licensed catalogue hands off to Spotify rather than faking a stream.

`Vue 3` `Vite` `Fastify` `Postgres`

[sonicflowapp.onrender.com](https://sonicflowapp.onrender.com) · source is private

### Building next
**CutPoint** cuts the network at each step of a checkout and reports the duplicate payments it causes. One flow, one bug class, a report that names the step.

## How I work

- Free infrastructure only. If it cannot run on a free tier, I do not ship it.
- Secrets live in environment variables, never in the repo, the README or a log.
- Tests pass before the push, and the README changes in the same commit as the code.
- Live first, then polish. A working URL beats a nice screenshot.

## Stack

Python and TypeScript, mostly. FastAPI or Fastify behind, Vue 3 in front, Postgres and Render underneath.

## Elsewhere

[github.com/vivek-sah23](https://github.com/vivek-sah23) · [viveksah535@gmail.com](mailto:viveksah535@gmail.com)
