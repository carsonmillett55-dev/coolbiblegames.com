 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/README.md b/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..0fcd85daae541888c5457e7b8c2abf33cd5a04f8
--- /dev/null
+++ b/README.md
@@ -0,0 +1,71 @@
+# AI Content Probability Browser Extension
+
+This Chrome extension scans visible comments on supported social/video platforms and estimates the probability that a viewed post/video/image is AI-generated.
+
+## Supported platforms
+- YouTube
+- Reddit
+- X / Twitter
+- Instagram
+- TikTok
+
+## File structure
+- `manifest.json` — Extension configuration (Manifest V3).
+- `content.js` — Platform detection, comment extraction, analysis logic, and floating sidebar UI.
+- `background.js` — Stores/retrieves latest per-tab analysis for popup usage.
+- `popup.html` — Extension popup UI.
+- `popup.js` — Loads cached tab analysis and provides manual refresh.
+- `styles.css` — Floating widget styles.
+- `build-extension.sh` — Creates a distributable ZIP package.
+
+## Download + test in your browser right now
+
+### Option A: If you already have this repo locally
+1. In this project directory, run:
+   ```bash
+   ./build-extension.sh
+   ```
+2. This creates:
+   ```
+   dist/ai-content-probability-extension.zip
+   ```
+3. To use in Chrome:
+   - Unzip it anywhere.
+   - Open `chrome://extensions`.
+   - Enable **Developer mode**.
+   - Click **Load unpacked**.
+   - Select the unzipped folder.
+
+### Option B: Download from GitHub as ZIP
+1. Open your GitHub repository in browser.
+2. Click **Code** → **Download ZIP**.
+3. Unzip locally.
+4. Open `chrome://extensions`.
+5. Enable **Developer mode**.
+6. Click **Load unpacked**.
+7. Select the extracted folder that contains `manifest.json`.
+
+## Quick test checklist
+1. Open a supported page with comments (e.g., YouTube video).
+2. Scroll so comments are visible.
+3. Verify the floating widget appears on the right side.
+4. Confirm values update:
+   - AI Probability
+   - Comments scanned
+   - AI claims
+   - Real claims
+   - Confidence
+5. Click extension icon and press **Refresh analysis**.
+
+## How scoring works (v1 heuristic)
+1. Collects up to 200 visible comments.
+2. Counts comments with AI-indicating keywords (e.g., `this is ai`, `ai generated`, `midjourney`, `fake`, `cgi`).
+3. Counts comments with real-indicating keywords (e.g., `this is real`, `not ai`, `not fake`).
+4. Computes score:
+   - `aiScore = (aiMentions * 2) - realMentions`
+   - Converted to a normalized `0-100` probability.
+
+## Notes
+- Results are based on visible comments and simple keyword matching.
+- This is a baseline heuristic and may produce false positives/negatives.
+- Architecture leaves room for future modules like API-based media detectors and reputation scoring.
 
EOF
)
