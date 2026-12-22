# For Vidhi 🤍 — Weekly Sunday Test Companion

A warm, comforting, single-file web experience built for **Vidhi** to help calm pre-test anxiety and self-doubt before her weekly Sunday coaching tests — designed specifically for **mobile and tablet** screens and automatic weekly reuse.

---

## ✨ Features

- **Auto Next-Sunday Countdown:** Automatically detects the upcoming **Sunday at 9:00 AM** every single week — share the same link every week with zero edits needed.
- **4-Second Deep Breath Pause:** Interactive breathing prompt on the landing screen to help her slow down and feel grounded.
- **Self-Doubt Melter:** Interactive worry cards that transform common pre-test overthinking into warm, personal reassurances when tapped.
- **Gentle Perspective Check:** A comforting mindset reminder that separates her worth and hard work from a single tough question.
- **Handwritten-Style Letter:** A heartfelt, long-distance-friendly note celebrating her consistency and effort.
- **Sunday Comfort Pass & Virtual Hug:** Keepsake promises plus a **Virtual Hug 🫂** button with rotating reassuring messages and soft petal confetti.
- **Mobile & Tablet First:** Built with `100dvh`, safe-area insets, fluid `clamp()` typography, and `48px+` touch targets for smooth phone and tablet viewing.

---

## 🚀 Hosting on GitHub Pages (1-Minute Setup)

1. Upload `index.html` and `README.md` to your GitHub repository (replacing any older multi-page HTML files).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Share your live link with Vidhi:
   `https://<your-username>.github.io/<repo-name>/`

---

## 🛠️ Optional Code Edits (`CONFIG`)

If you ever want to change the test time, letter note, worry cards, or virtual hug messages, open `index.html` and edit the `CONFIG` object at the top of the `<script>` tag:
- `testHour` / `testMinute` — default Sunday test time (`9:00 AM`)
- `exam` — test title (default: `Sunday Coaching Test`)
- `treat` & `note` — post-test call/treat line and letter paragraph
- `doubts`, `quizOptions`, `hugMessages` — interactive prompts and replies
