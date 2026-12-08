# Study Space Plus

A lightweight medical study dashboard that runs as a static website on GitHub Pages.

## Included features
- Pomodoro focus timer with focus, short break, and long break modes
- Adjustable task list, due dates, priorities, and completion progress
- Study schedule with date, time, duration, and category
- Medical topic tracker by specialty and confidence level
- Guideline/resource references attached to medical topics
- Flashcards with due-card review and increasing spaced-repetition intervals
- Reference library for links and local files (IndexedDB where supported)
- Weekly focus minutes and session chart
- Quick notes
- Emergency medicine quick links and simple educational calculators
- JSON export/import backup

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` to the repository root.
3. Go to **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Wait for the deployment to complete. GitHub will show the site URL in Pages settings.

## Technical details
- No Node.js, React, build process, external libraries, API keys, or server required.
- Works as a static website on GitHub Pages.
- Data is stored locally in the browser. It does not sync across devices or browsers.
- Use **Tools → Export backup** to download dashboard data. Uploaded reference files are stored separately in browser IndexedDB and are not included in the JSON backup.
- Clear browser storage only after exporting a backup if you want to keep your data.

## Clinical safety
The included calculators are simple educational helpers, not validated clinical decision support. Confirm formulas, units, results, and clinical decisions using trusted references and local protocols. The app does not replace clinical judgment.
