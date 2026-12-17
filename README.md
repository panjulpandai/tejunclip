# Video to Work Instruction

A single-page website that turns a video into a work instruction with annotated screenshots.
Everything runs in your browser. Your video file is never uploaded or stored by the site.

## Put it online with GitHub Pages (free)

1. Create a new repository on GitHub (for example `work-instruction`). Public is fine, because the page contains no secrets.
2. Upload `index.html` to the repository (Add file > Upload files).
3. Go to **Settings > Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch", choose the `main` branch and the `/ (root)` folder, then Save.
5. After a minute, your site is live at `https://YOUR-USERNAME.github.io/work-instruction/`.

## How to use it

1. Open the site and paste your Gemini API key (free at https://aistudio.google.com/apikey).
2. Choose a video from your computer.
3. Click **Create work instruction**.
4. Edit any text by clicking on it, remove steps you don't need, then download as HTML or print to PDF.

## Important notes

- **Never put your API key in the code or the repository.** The page asks for it each time and keeps it only in memory.
- Videos are processed locally for frame selection. To write the steps, the page sends up to about 90 small screenshots to Google's Gemini API using your key. If your content is confidential, check Google's terms for your API tier.
- Use MP4 (H.264) videos. Other formats may not play in your browser.
- Always review the result. The AI can pick the wrong moment, place a circle in the wrong spot, or miss details such as torque values and safety steps.
- Long videos take longer, because each step needs the video to seek and compare frames. Videos up to a few minutes work best.
