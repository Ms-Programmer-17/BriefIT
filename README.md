# BriefReady — Think Together

BriefReady turns an informal project request into an evidence-based draft brief. The core review runs locally in the browser using TypeScript patterns and project-specific JSON-like checklist definitions. No API key, account, database or external integration is required for the core workflow.

## Features

- Paste a client request or load one of four examples.
- Auto-detect or manually select one of six project types.
- Classify checklist fields as Confirmed, Unclear or Missing.
- Show matched phrases as evidence for Confirmed and Unclear items.
- Flag vague wording.
- Generate an editable brief containing only matched confirmed details.
- Generate up to seven prioritised client questions.
- Switch between friendly and formal question wording.
- Copy questions/brief or download the brief as a text file.
- Responsive desktop and mobile interface.

## Technology

- React + TypeScript
- Vite
- Tailwind CSS (project styling also uses a dedicated CSS design system)
- Lucide React icons
- Browser-side rules engine and checklist data
- Vitest for automated engine tests

## Run locally

Install Node.js (LTS), then:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Build and preview

```bash
npm run build
npm run preview
```

## Run tests

```bash
npm test
```

## Deploy

### Vercel
1. Push this project folder to a GitHub repository.
2. Sign in to Vercel and import that repository.
3. Framework preset: Vite.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Deploy. No environment variables are required for the core application.

### Netlify
1. Import the GitHub repository.
2. Build command: `npm run build`.
3. Publish directory: `dist`.

## Architecture

```text
React UI
  ├── Request input and project-type selector
  ├── Review dashboard and evidence cards
  ├── Editable brief / question pack / export
  └── Local state
       |
       v
TypeScript analysis engine
  ├── Project-type detection
  ├── Checklist pattern matching
  ├── Vague-term scan
  ├── Confirmed / Unclear / Missing classification
  └── Question and brief generation
       |
       v
Project checklist and vague-term data
```

## Important interpretation and limitations

- A Confirmed result means a checklist pattern found a matching phrase in the original request. It does not mean the client has formally approved the requirement.
- Unclear wording is flagged when a matched phrase contains a known vague term.
- Missing means the current project's checklist did not find a matching phrase. It does not prove the detail is universally required.
- Pattern matching is deterministic and may miss unusual wording, synonyms, spelling errors or context. Review the quote and classification before sending a brief.
- The clarity score is the percentage of checklist fields classified Confirmed. It is a checklist coverage indicator, not project completion or a guarantee of request quality.
- The current tone selector changes the wording of generated questions using a simple local transformation; it is not an AI language model.
- Optional LLM support is not implemented in this build. No API or AI model is called.

## Team contributions

Update this section to accurately reflect the work completed by each team member.

- **THATHAPPAGARI ANITHA — Team Leader:** product scope, checklist/rules engine, analysis logic, question and brief generation, test cases and documentation.
- **JAGADEESH KRISHNA — Team Member:** frontend/UI, responsive layout, result presentation, editing/export interactions, integration and deployment.

## AI and external-tool disclosure

This project uses React, TypeScript, Vite, Tailwind CSS and Lucide React. The source was created with AI assistance and must be reviewed, understood, tested and accurately disclosed in the event submission. No external AI API, model, dataset or server-side service is used by the core application.
