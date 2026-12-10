FORNO static website — Vercel deployment

IMPORTANT: index.html must remain at the project root (not inside a nested folder).

Deploy with Vercel CLI:
1. Extract this folder.
2. Open a terminal in the folder containing index.html and vercel.json.
3. Run: vercel --prod
4. Follow the prompts and assign the deployment to the intended Vercel project.

If deploying from Git:
- Put index.html and vercel.json in the repository root.
- In Vercel Project Settings > Build and Deployment, use Framework Preset: Other.
- Leave Build Command empty (no build step is needed).
- Set the Output Directory to the project root / default static output; do not point it to a nonexistent dist or build folder.
- Redeploy, then check the deployment's Source/Output view contains index.html at the root.

This is a static front-end prototype. It does not process payments or send orders to FORNO.
