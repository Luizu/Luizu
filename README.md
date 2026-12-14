[![Luiz Castilho · Full-stack engineering and applied AI](https://raw.githubusercontent.com/Luizu/lcastilho.com/main/apps/web/public/brand/github-social-preview.png)](https://www.lcastilho.com/pt-br)

# Luiz Castilho

**Senior Full Stack Engineer · TypeScript, Node.js, React & Applied AI**

I build commerce systems that are easier to operate: shipping rules the ops team can change without a deploy, checkout flows that handle retries safely, and AI features with a budget and a fallback.

[Portfolio & case studies](https://www.lcastilho.com/pt-br) · [LinkedIn](https://www.linkedin.com/in/luiz-castilho/)  
Vila Velha, Brazil (UTC−3) · Open to remote roles

## 01 / Field notes from production

| In production | What changed |
| :--- | :--- |
| **349,000 orders** | Brought in-store orders into the same history as online purchases. |
| **3 → 1 steps** | Turned a three-step manual dispatch process into one action with webhook tracking. |
| **155 → 39 ms** | Cut point-of-sale printing latency. |

**How I design for failure.** A payment retry should not charge twice. A model response must pass validation, stay within the tenant’s budget, and have a fallback that works without the model.

## 02 / Under the hood

**[lcastilho.com](https://github.com/Luizu/lcastilho.com)** is my public workbench: a bilingual Next.js and TypeScript monorepo with typed MDX, shared design tokens, and Playwright tests. I wanted anyone to be able to clone it and run it without API keys, so the external services have local adapters.

```bash
pnpm install
pnpm dev
```

[Browse the source and setup instructions →](https://github.com/Luizu/lcastilho.com#local-development-zero-config)
