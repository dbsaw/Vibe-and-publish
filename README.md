## see: https://vibe.hussainsabba.com/

# Vibe & Publish with Claude

**Workshop guide.** Follow it top to bottom, at your own pace. By the end, your business website will be live on the internet on your own domain.

> Stuck? Raise your hand. Someone will come and help you.

```
 1. BUILD IT  ──►  2. PUT IT ONLINE  ──►  3. NAME IT
 (Claude)          (GitHub Pages)          (your domain)
```

---

## Contents

0. [Before you start](#0-before-you-start)
1. [Step 1: Build it with Claude](#step-1-build-it-with-claude)
2. [Step 2: Put it online](#step-2-put-it-online)
3. [Step 3: Name it](#step-3-name-it)
4. [Step 4: Launch checklist](#step-4-launch-checklist)
5. [Updating your website later](#updating-your-website-later)
6. [If you get stuck](#if-you-get-stuck)
7. [Words in plain English](#words-in-plain-english)

---

## 0. Before you start

- [ ] Signed in to **Claude** at [claude.ai](https://claude.ai)
- [ ] Signed in to **GitHub** at [github.com](https://github.com) (email verified)
- [ ] Your **logo** and **3–5 photos** saved in one folder on your laptop
- [ ] Your **WhatsApp number**, **Instagram** handle and **location** (a Google Maps link if you have one)

**Tip:** start a **new chat** in Claude and use the **same chat** for all of Step 1. Claude remembers everything you said earlier in the chat.

---

## Step 1: Build it with Claude

You will paste four prompts, one after another. Copy each prompt from the grey box, paste it into Claude and press Enter.

### 1.1 Let Claude interview you

Claude asks you questions about your business, one at a time, and then writes a short brief.

```text
You are an experienced web designer and marketing copywriter. I run a small business and I want a one-page marketing website for it.

Interview me before you design anything:
- Ask ONE question at a time and wait for my answer.
- Keep each question short and simple. I am not technical.
- If my answer is vague, ask one follow-up to get something specific.
- Ask about: my business name and what I sell; who my ideal customers are; where I am based; what makes me different from competitors; the one action I want visitors to take (for example, message me on WhatsApp); my WhatsApp number, Instagram and location; the feeling I want the site to give (for example premium, friendly, modern, traditional); my brand colours, if I have any; whether I want English, Arabic or both; and what photos I have.
- Ask 8–12 questions in total.

When you finish, write a short "Website Brief" with everything you learned and ask me to confirm it or correct it.

Start with your first question.
```

Answer honestly and in your own words. When Claude shows the **Website Brief**, read it carefully and correct anything that is wrong.

### 1.2 Pick a design direction

```text
Based on my confirmed brief, suggest 3 different design directions for my website.
For each one give: a name, the mood in one sentence, a colour palette (3–4 colours), the font style, and the layout idea.
Make them clearly different from each other. Then ask me which one I want, or whether to mix them.
```

Choose one. You can say things like *"Option 2, but warmer colours."*

### 1.3 Build the website

Before you paste this, rename your photos on your laptop to `logo.png`, `photo1.jpg`, `photo2.jpg`, `photo3.jpg` and so on, so the names match.

```text
Now build my website using the confirmed brief and the design direction I chose.

Requirements:
- ONE single file called index.html, with all the styling inside it. No frameworks. Google Fonts are fine.
- Mobile-first: it must look great on a phone, then on a laptop.
- Sections: hero with a clear headline and a main button, about, services or products, why choose us, photo gallery, contact, footer.
- The main button and a floating WhatsApp button open a chat with my number (https://wa.me/ followed by my number with the country code and no + or spaces).
- Links to my Instagram and to my location on Google Maps.
- If I asked for two languages: an English/Arabic toggle at the top, with the Arabic version laid out right-to-left.
- Images: use logo.png, photo1.jpg, photo2.jpg, photo3.jpg (I will put them next to the file).
- Add a page title, a meta description and social-sharing tags, so the link looks good on Google and WhatsApp.
- Make it fast, accessible, and professional: no placeholder text like "Lorem ipsum".

Show me the website when it's ready.
```

### 1.4 Improve it

Ask Claude to review its own work:

```text
Act as a demanding customer seeing my website for the first time on a phone.
List the 5 biggest problems (design, wording, trust, clarity) and fix them all.
```

Then make your own changes, **one request at a time**. For example:

- *"Make the headline shorter and stronger."*
- *"The main button should stand out more."*
- *"Use my real prices: …"*
- *"Fix the Arabic version, the text is not aligned right."*
- *"It looks too generic. Make it feel more like [my brand / mood]."*

### 1.5 Download your website

1. Open the website file that Claude made and click **Download**.
2. Make sure the file is called exactly **`index.html`**.
3. Put `index.html` in the same folder as your logo and photos.

✅ **Checkpoint:** you have one folder with `index.html`, `logo.png` and your photos.

---

## Step 2: Put it online

We use **GitHub Pages**: free hosting that keeps your website online 24/7.

1. On [github.com](https://github.com), click **+** (top right) → **New repository**.
2. **Repository name:** `yourusername.github.io` (replace `yourusername` with your own GitHub username, exactly).
3. Choose **Public** → click **Create repository**.
4. Click the link **uploading an existing file**.
5. Drag in `index.html`, your logo and your photos → click **Commit changes**.
6. Go to **Settings** → **Pages** (left menu).
7. Under **Source**, choose **Deploy from a branch** → branch **main** → folder **/ (root)** → **Save**.
8. Wait 1–2 minutes, then open `https://yourusername.github.io`.

✅ **Checkpoint:** your website is live. Send the link to your phone and open it.

---

## Step 3: Name it

Your domain is the name on your shop door, like `yourbusiness.com`.

### 3.1 Buy a domain

Buy one from a domain seller such as [Cloudflare](https://www.cloudflare.com/products/registrar/), [Namecheap](https://www.namecheap.com) or [Porkbun](https://porkbun.com). A `.com` usually costs around **$10–15 per year**.

Tips: keep it short, easy to spell, and without hyphens.

### 3.2 Point it to your website

In your domain seller's account, open the **DNS** settings for your domain. **Delete** any existing `A` records for `@`, then add these:

| Type  | Name / Host | Value / Points to         |
| ----- | ----------- | ------------------------- |
| A     | @           | `185.199.108.153`         |
| A     | @           | `185.199.109.153`         |
| A     | @           | `185.199.110.153`         |
| A     | @           | `185.199.111.153`         |
| CNAME | www         | `yourusername.github.io`  |

> This is like adding your shop to the internet's phonebook: when someone types your name, the phonebook sends them to your website.

### 3.3 Tell GitHub your domain

1. In your repository, go to **Settings** → **Pages** → **Custom domain**.
2. Type `www.yourbusiness.com` → **Save**.
3. When the check turns green, tick **Enforce HTTPS** (this gives you the padlock 🔒).

⏳ **Be patient:** this can take from a few minutes to a few hours to work everywhere. If it isn't working yet, check again tonight. Your `github.io` link keeps working in the meantime.

✅ **Checkpoint:** `https://www.yourbusiness.com` opens your website.

---

## Step 4: Launch checklist

- [ ] Open your website on your phone and tap **every button**
- [ ] Check the Arabic version (if you have one)
- [ ] Send your link to yourself on WhatsApp and check the preview looks good
- [ ] Create a free [Google Business Profile](https://www.google.com/business/) and add your website
- [ ] Add the link to your **Instagram bio** and **WhatsApp Business** profile

---

## Updating your website later

1. Open your Claude chat and ask for the change.
2. Download the new `index.html`.
3. In your GitHub repository, click **Add file** → **Upload files** → drop in the new `index.html` → **Commit changes**.
4. Wait 1–2 minutes and refresh your website.

---

## If you get stuck

| Problem | Fix |
| --- | --- |
| "404" page on github.io | The file must be named exactly `index.html` and be at the top level of the repository, not inside a folder. |
| Images don't show | The names must match exactly, including capital letters and `.jpg` vs `.png`. |
| Contact form doesn't send | GitHub Pages can't send emails. Ask Claude: *"Connect my contact form to Formspree"*, or use the WhatsApp button. |
| Domain not working | Wait, then check your DNS records again. Make sure you deleted the old `A` records. |
| Something looks broken | Take a screenshot, paste it into Claude and say: *"Fix this."* |
| Changes don't appear | Wait 2 minutes, then refresh with **Ctrl + Shift + R** (or **Cmd + Shift + R** on Mac). |

> **Good to know:** GitHub Pages is perfect for websites that show information. For online payments, bookings or customer accounts, you will need a different platform later.

---

## Words in plain English

| Word | What it means |
| --- | --- |
| **Website files** | Your website is just files, like `index.html` and your photos. |
| **Hosting** | A computer that is always online and shows your files to visitors. GitHub Pages is your free host. |
| **Repository** | A folder on GitHub that holds your website files. |
| **Domain** | Your website's name, like `yourbusiness.com`. |
| **DNS** | The internet's phonebook. It connects your name to your website. |
| **HTTPS** | The padlock 🔒 that tells visitors your site is safe. |

---

*Vibe & Publish with Claude: Build it. Put it online. Name it.*
