<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1e9LqqjLiQtQC4PFZrj3C81ZMPG5K94jx

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Claude Code : design UI

- **Skill UI/UX Pro Max** (`.claude/skills/ui-ux-pro-max/`) : base de styles, palettes, typos et règles UX que Claude Code consulte automatiquement pour les tâches d'interface. Recherche manuelle : `python3 .claude/skills/ui-ux-pro-max/scripts/search.py "dashboard santé" --domain style`.
- **MCP 21st.dev** (`.mcp.json`) : composants UI générés via 21st.dev. Créez une clé sur https://21st.dev/mcp puis exportez-la avant de lancer Claude Code : `export API_KEY_21ST=...`. Ne commitez jamais la clé.
