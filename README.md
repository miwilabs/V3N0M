# V3N0M

**Windows edition 0.7.0** · LABS by MIWI

[Download the Windows x64 installer](https://miwilabs.ch/v3n0m/V3N0M-0.7.0-setup.exe) · [Watch the 20-second ad](https://miwilabs.ch/v3n0m/V3N0M.mp4) · [License](https://miwilabs.ch/v3n0m/LICENSE.txt)

Give multiple AI clients one brief, see who is working and inspect the proposed change before applying it. This repository distributes the installer and documentation. The application is proprietary.

## First run

1. Use Windows x64 with Microsoft Edge WebView2. The installer is unsigned. Compare the SHA-256 digest with [the published checksum](https://miwilabs.ch/v3n0m/SHA256SUMS.txt) before installing. Setup runs for the current user.
2. Start with an empty office. Press F1 for the guide. Choose Local edit for an offline replacement, or use Settings → Connections to enable a supported desktop client or add an API endpoint. Claude, DeepSeek and Qwen require your own account, matching endpoint, key and model ID. Local compatible servers also work.
3. In Settings → Team, choose a supervisor or leave Adaptive on. The first available seated client leads. Newly saved API clients join automatically up to seven seats unless you turn this off. Clear seats to start over without deleting saved connections. Use one client directly or choose Supervised for a plan, parallel drafts and review.
4. Review recipients and context before sending. Providers may charge for each request and retain data. Protect secrets. Optional JavaScript build checks and tests require Node.js installed in `C:\Program Files\nodejs`. Only enable test execution or automatic writes for trusted projects. Keep backups and check results independently.

## Licensing

Free for personal use. Professional use requires a subscription per user at CHF 4.90 monthly or CHF 30 annually. [Choose a subscription](https://v3n0m.miwilabs.ch/#license). Keep your Stripe receipt as proof. Contact ceo@miwilabs.ch before renewal to cancel. MIWI claims no rights in what you make. You can sell your work. Provider terms and third-party rights still apply. Share the official link instead of redistributing V3N0M.

Report problems in Issues with your Windows and app versions. Omit API keys, private prompts and project files.