# ⌨️ Katiplik Yazma Pratiği (Court Clerk Typing Practice)

A typing practice tool for the **Zabıt Kâtipliği** (court clerk) typing exam in Turkey. Pick a legal text, type it for 3 minutes, and get a detailed word-by-word analysis of your correct, wrong, skipped and extra words.

🔗 **Live demo:** [brcylcn.github.io/text-exam](https://brcylcn.github.io/text-exam/)

> The interface and practice texts are in Turkish 🇹🇷

---

## ✨ Features

### 📚 Practice texts
- **30 ready-to-use texts** on legal topics (criminal law, procedure, civil law, petition writing, archiving and more), about 300 words each.
- **Search** by title, topic or any word in the text.
- **🎲 Random text** button for unbiased practice.
- Each card shows your **best score** for that text.

### ⏱️ Exam simulation
- **3-minute timer** that ends the attempt automatically, with a warning animation in the last 30 seconds.
- **Paste and drag-and-drop are disabled**, just like the real exam.
- **Live checking:** As you type, the source text highlights correct words in bold and mistakes in red, and auto-scrolls to where you are.
- A warning appears if you try to leave the page during an attempt.

### 📊 Detailed results
- **Metrics:** correct, wrong, skipped and extra words, total typed words, correct words per minute, accuracy, error rate and longest correct streak.
- **Practice evaluation** against the exam criteria:
  - ✅ 90 correct words target
  - ✅ Error rate at or below 40%
  - ✅ Fewer than 14 skipped words
  - ✅ Extra/repeated words and spelling errors
- **Word-by-word comparison** with color coding: correct, wrong (`typed → correct`), skipped `[word]` and extra `+word`.

### 💾 Attempt history
- The last 100 attempts are saved in the browser with `localStorage`. Nothing is required on a server for this.

## 🧠 How the Scoring Works

The typed text is compared to the source text with a **word-level Levenshtein (edit distance) alignment**. This makes it possible to tell apart:

| Type | Meaning |
|------|---------|
| ✅ Correct | The word matches the source exactly |
| ❌ Wrong | A different or misspelled word in place of the source word |
| ⏭️ Skipped | A source word that was not typed |
| ➕ Extra | A word that does not exist in the source, or a repeat |

Words are compared case-insensitively using Turkish locale rules (`tr-TR`), so `I/ı` and `İ/i` are handled correctly.

For live checking, a separate alignment only compares against the part of the text you have reached, so words you have not typed yet are not counted as skipped.

> ⚠️ The results are an approximate evaluation for practice only and do not replace the official exam committee's decision. Line skipping is not measured, because text layout varies between browsers.

## 📩 Result Notifications

When an attempt ends, the results are sent to the project owner's email via [Formspree](https://formspree.io). The submission includes:

- Text number and title, date and time
- How the attempt ended (time ran out or stopped early) and the time used
- All metrics and a list of errors
- The full text typed by the user
- The visitor's **IP address** (looked up with [ipify](https://www.ipify.org))

## 🛠️ Built With

- HTML5
- CSS3 (grid, flexbox, custom properties, responsive design)
- Vanilla JavaScript (Fetch API, `localStorage`)
- [Formspree](https://formspree.io) for email submissions
- [ipify](https://www.ipify.org) for the IP lookup

No libraries, frameworks or build steps. The whole app, including all 30 texts, lives in a single `index.html` file.

## 📁 Project Structure

```
text-exam/
├── index.html    # The whole app (HTML + CSS + JS + texts)
└── README.md
```

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/brcylcn/text-exam.git
   cd text-exam
   ```
2. Open `index.html` in your browser. That's it! 🎉

## ⚙️ Customization

All settings are at the top of the `<script>` section in `index.html`:

```js
const TEST_SECONDS = 180;           // Exam duration in seconds
const TARGET_CORRECT_WORDS = 90;    // Correct word target
const FORMSPREE_ENDPOINT = "https://formspree.io/f/xxxxxxx"; // Your Formspree form
```

### 📩 Use your own Formspree form

1. Create a free account at [formspree.io](https://formspree.io) and set up a new form.
2. Replace `FORMSPREE_ENDPOINT` with your own form URL.

### 📝 Add a new practice text

Add a new object to the `TEXTS` array:

```js
{
  "id": 31,
  "title": "Text Title",
  "text": "the full practice text goes here",
  "wordCount": 300,
  "preview": "the first few words shown on the card…"
}
```

## 🌐 Deploying with GitHub Pages

1. Go to **Settings → Pages** in your repository.
2. Under **Source**, choose `Deploy from a branch`, then select the `main` branch and the `/ (root)` folder.
3. Save. Within a few minutes the page will be live at `https://<your-username>.github.io/text-exam/`.

---

