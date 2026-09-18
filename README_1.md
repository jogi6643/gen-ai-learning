# Backend to GenAI — revision dashboard

Ek single-file interactive dashboard: Projects 1–7 (Simple LLM Chat → Evaluation &
Guardrails), har tool ka explanation, naape hue number, interview question bank,
flashcard drill aur Project 8 se pehle ki checklist. English / Hinglish toggle.

## Chalane ke liye

Bas `index.html` ko browser me kholo. Koi build nahi, koi server nahi, koi
dependency nahi — ek hi file hai.

```bash
open index.html          # macOS
```

## GitHub Pages par daalne ke liye

```bash
git init
git add -A
git commit -m "genai journey dashboard"
git branch -M main
git remote add origin git@github.com:<username>/genai-journey.git
git push -u origin main
```

Phir GitHub par: **Settings → Pages → Source: Deploy from a branch → main / (root)**

URL milega: `https://<username>.github.io/genai-journey/`

`.nojekyll` file zaroori hai — bina uske Jekyll `_` se shuru hone wale naam
chhupa deta hai. Isliye wo repo me rehni chahiye.

## Progress kahan save hota hai

Browser ke `localStorage` me, key `genai-journey/v1`. Isme jaata hai: language,
theme, tick kiye hue concepts, interview me "known" mark kiye sawaal, aur
flashcard ke Leitner box.

Iska matlab: **progress usi browser me rehta hai.** Doosre laptop par shuru se
milega. Ye jaan-boojhkar hai — koi backend nahi, koi account nahi.

## Naya project jodna ho to

`index.html` ke andar `const PROJECTS = [...]` array me ek object jodo. Baaki
sab (roadmap table, sidebar, progress bar) usi array se bana hai, to aur kuch
badalna nahi padega.

Har localized string `L('English text', 'Hinglish text')` hai.

## Content ka source

Projects 1–7 ka content `GENAI/` folder ke asli repo se liya gaya hai —
`chat-app`, `rag-chat`, `agent-tools`, `mcp-server`, `langgraph-langchain-agent`,
`production-rag-api`. Saare number asli terminal run se hain.
