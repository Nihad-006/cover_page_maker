# 📄 Cover Page Maker

Make a neat assignment cover page in under a minute. Type your details, watch the page update, and save it as a PDF. No sign-up, no app to install, and nothing you type leaves your device.

### 👉 [Open Cover Page Maker](https://nihad-006.github.io/cover_page_maker/)

---

## Quick start

1. **Open the link above** (works on phone and computer).
2. **Fill in the boxes**: institution, department, course, your name, and so on.
3. **Check the preview.** It updates as you type.
4. **Tap "Save as PDF"** and follow the short print steps below.

## Saving as PDF

When the print window opens, set these three things:

| Setting | Choose |
| --- | --- |
| Destination | **Save as PDF** |
| Margins | **None** |
| Background graphics | **On** (turn it on, or the faint watermark will be missing) |

Then tap **Save**.

> **Phone tip:** If the print window does not open, use your browser menu: **Share → Print**, then save as PDF.
> **Computer tip:** Press **Ctrl + P** (Windows) or **Cmd + P** (Mac).

## What you can change

| Option | What it does |
| --- | --- |
| **Layout** | *Classic* looks like the original. *Balanced* moves the course details lower and keeps "Submitted by" and "Submitted to" side by side. |
| **Font** | Choose Original (decorative), Classic (Times New Roman), Elegant (Playfair Display) or Modern (Lato). |
| **Header** | College name, department and document type (Assignment, Lab Report, etc.). |
| **Course details** | Course code, title, assignment number, date, remarks. |
| **Student** | Your name, registration number and session. |
| **Teacher** | Type one line per row. |
| **Logo** | Upload your own logo. It also becomes the faint watermark. Tap **Use Sylhet logo** to go back to the default. |

## Common questions

**The page is blank or my changes are missing.**
Wait a minute, then refresh. On a computer, use **Ctrl/Cmd + Shift + R**.

**The watermark or grey highlight behind "ASSIGNMENT" is missing in the PDF.**
Turn on **Background graphics** in the print window.

**The PDF has extra margins or two pages.**
Set **Margins** to **None** and **Scale** to **100%** (Default).

**A long line looks cut off or wraps.**
Try a different **Font**, or shorten the text a little.

**Is my information saved anywhere?**
No. Everything stays in your browser. Close the page and it is gone, so save your PDF first.

---

## বাংলায় সংক্ষেপে

1. উপরের লিংকে ঢুকুন।
2. বক্সগুলোতে আপনার তথ্য লিখুন (নাম, রেজি. নং, কোর্স কোড ইত্যাদি)।
3. পাশের প্রিভিউতে কভার পেজ দেখে নিন।
4. **Save as PDF** চাপুন।
5. প্রিন্ট উইন্ডোতে **Destination: Save as PDF**, **Margins: None** দিন এবং **Background graphics** চালু করুন।
6. **Save** চাপুন।

---

## For developers

The whole app is one file, `index.html` (HTML, CSS and JavaScript). There is no build step.

**Run locally:** download `index.html` and open it in a browser.

**Deploy with GitHub Pages:**

1. Put `index.html` in the root of your repository. The name must be exactly `index.html`, in lowercase.
2. Go to **Settings → Pages**.
3. Set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then save.
4. Wait a minute or two. Your site will be at `https://<username>.github.io/<repository-name>/`.

**Change the defaults:** edit the `D` object near the bottom of `index.html` (college name, course, teacher, and so on). The default logo is stored in the `gear` variable as a base64 image.

**Fonts:** Almendra SC, Patrick Hand, Playfair Display and Lato load from Google Fonts. Offline, the browser uses a plain fallback font.

## Note

The sample college, course and teacher details are examples. Replace them with your own, and make sure you are allowed to use any logo you upload.
