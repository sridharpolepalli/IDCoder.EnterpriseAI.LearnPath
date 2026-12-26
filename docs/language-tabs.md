# Graphical language tabs

Required labels:

- `.NET (C#)`
- `Python`

Behaviour:

1. Only the selected language content is visible.
2. The selected language is stored in `localStorage` under `idcoder.learnpath.language`.
3. Code blocks have syntax highlighting and a copy button.
4. Tabs remain usable on desktop, tablet, and mobile.
5. Markdown tables and stacked headings are not a substitute for tabs.

Module 01 viewer: `IDCoder.EnterpriseAI.Module01.DotNetFundamentals/viewer/index.html`

Serve it with:

```powershell
cd IDCoder.EnterpriseAI.Module01.DotNetFundamentals
python -m http.server 8765
```

Then open `http://localhost:8765/viewer/`.
