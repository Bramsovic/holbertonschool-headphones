## 📄 Project description

You will use:

* semantic HTML
* custom CSS
* responsive design
* accessibility good practices

👉 Final objective: **your page should look the same as the Figma file**.

---

## 🧠 What you will practice

* Reading and using a **Figma** file (margins, colors, typography, spacing)
* Structuring a page from **top to bottom**
* Using **CSS variables**
* Building **reusable components**
* Making the page **responsive** (desktop → mobile at `max-width: 480px`)
* Working **without** JS and **without** Bootstrap

---

## 🖼️ Design / Figma

1. Create a Figma account
2. Open the project and **“Duplicate to your Drafts”** to see all details
3. If fonts are missing, download:

   * `Source Sans Pro`
   * `Spin-Cycle-OT`

Some values in Figma are floats (e.g. `13.333px`) → you can **round them**.

---

## ✅ Requirements

* ❌ **No external CSS framework** (no Bootstrap, no Tailwind, etc.)
* ❌ **No JavaScript**
* ✅ Only **HTML + CSS**
* ✅ **Max width of the content: 1000px**, centered
* ✅ **Mobile version below 480px**
* ✅ Links `:hover` / `:active` color: **`#FF6565`**
* ✅ Buttons `:hover` / `:active`: **`opacity: 0.9`**

---

## 📁 Repository

* **GitHub repo:** `holbertonschool-headphones`
* Main file to submit for this task: **`README.md`**

Each task will have its own HTML/CSS pair:

| Task | HTML file        | CSS file          |
| ---- | ---------------- | ----------------- |
| 0    | `0-index.html`   | `0-styles.css`    |
| 1    | `1-index.html`   | `1-styles.css`    |
| 2    | `2-index.html`   | `2-styles.css`    |
| 3    | `3-index.html`   | `3-styles.css`    |
| 4    | `4-index.html`   | `4-styles.css`    |
| 6    | `100-index.html` | `100-styles.css`  |
| 7    | `101-index.html` | `101-styles.css`  |
| 8    | —                | `102-styles.scss` |

(Each task starts from the previous one.)

---

## 🧩 Tasks overview

### 0. Read and be familiar with Figma

* Open/duplicate the Figma
* Check all spacings, fonts, colors
* **Deliverable:** this README

---

### 1. Header

* Build the **top part**: navbar + hero
* Start from a **clean reset**
* Use **generic selectors** (no over-specific CSS)
* Files: `0-index.html`, `0-styles.css`

---

### 2. “What we do…” section

* Add the **services / features** section
* Use the **provided icon font** (`holberton_school-icon.zip`)
* Try to make **reusable cards**
* Files: `1-index.html`, `1-styles.css`

---

### 3. “Our results” section

* Add the **results / stats** section
* Reuse components from previous task
* Files: `2-index.html`, `2-styles.css`

---

### 4. Contact us

* Add a **contact form**
* You can add small UX details/validation
* Files: `3-index.html`, `3-styles.css`

---

### 5. Footer

* Add the final footer (logo + social + copyright)
* Page should now be **complete**
* Files: `4-index.html`, `4-styles.css`

---

### 6. Replace background image with code (advanced)

* In **“Our results”**: draw pentagons **with CSS only**
* No image file
* Files: `100-index.html`, `100-styles.css`

---

### 7. Animate items (advanced)

* Add animations to items in:

  * “What we do…”
  * “Our results”
* On hover or all the time
* Files: `101-index.html`, `101-styles.css`

---

### 8. SASS (advanced)

* Convert your CSS into SASS
* File: `102-styles.scss`
* Compile with:

  ```bash
  sass 102-styles.scss > 101-styles.css
  ```

---

## 📱 Responsive behavior

* At **480px or less** → switch to **mobile layout**
* Menu, hero, cards should **stack vertically**
* Keep **max width = 1000px** on desktop
* Content should always be **centered**

---

## 🧪 Manual QA

This project **must be reviewed manually**.

Check:

1. Page looks like the Figma
2. No JS / no framework
3. Hover styles are correct
4. Mobile version works at `480px`
5. HTML is clean and well structured

---

## 🚀 How to run

No build, no backend.

1. Clone the repo

   ```bash
   git clone https://github.com/<your-username>/holbertonschool-headphones.git
   cd holbertonschool-headphones
   ```
2. Open the HTML file in your browser:

   * start with `0-index.html`
   * then test `1-index.html`, `2-index.html`, etc.

---

## 🛠️ Technologies

* HTML5
* CSS3
* (optional) SASS for advanced task

---
