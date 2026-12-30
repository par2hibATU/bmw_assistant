PARTHIB'S BMW ASSISTANT — VERSION 0.1

Files:
- index.html: app interface and basic navigation/voice logic
- manifest.json: installable web-app metadata
- sw.js: basic offline caching

Deploy:
1. Create a GitHub repository named parthibs-bmw-assistant.
2. Upload all four files to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, branch main, folder /(root), then Save.
4. Wait for GitHub Pages to publish the URL.
5. On iPhone, open that URL in Safari, tap Share > Add to Home Screen, enable Open as Web App, then Add.

Notes:
- This prototype stores destinations locally in the browser on this iPhone.
- Apple Maps links are opened through maps.apple.com.
- Browser speech recognition support varies on iOS. Siri remains the reliable voice option.
- Bluetooth-triggered greeting is configured separately in iOS Shortcuts.
- This app does not connect to vehicle modules or control climate/locks.
