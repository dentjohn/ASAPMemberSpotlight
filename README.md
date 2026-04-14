# ASAP Member Spotlight — Hosted Form

A polished, hosted web form for collecting ASAP member profiles. Submissions are stored in Netlify and an email notification is sent automatically to `john@asap-invests.com` — no email client required from the member.

## What's in this repo

| File | Purpose |
|------|---------|
| `index.html` | The member survey form (Netlify Forms–enabled) |
| `success.html` | Confirmation page shown after submission |
| `netlify.toml` | Netlify build/redirect configuration |

---

## One-Time Setup (~10 minutes)

### Step 1 — Push to GitHub

1. Go to [github.com](https://github.com) and create a **new repository** named `asap-spotlight` (private is fine).
2. Upload all three files (`index.html`, `success.html`, `netlify.toml`) to the repo root.  
   Or from the command line:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/asap-spotlight.git
   git push -u origin main
   ```

### Step 2 — Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and sign up / log in (free).
2. Click **"Add new site" → "Import an existing project"**.
3. Connect your GitHub account and select the `asap-spotlight` repo.
4. Leave all build settings blank (no build command, publish directory = `.`).
5. Click **"Deploy site"**. Netlify will publish in ~30 seconds.
6. *(Optional)* Rename your site: **Site configuration → Site details → Change site name** → e.g. `asap-spotlight`.  
   Your live URL will be: `https://asap-spotlight.netlify.app`

### Step 3 — Configure the Email Notification

This is the key step that routes submissions to your inbox:

1. In Netlify, go to **Forms** (left sidebar).
2. After the first real submission arrives, your form (`member-spotlight`) will appear here.  
   *(You can also trigger detection by visiting the live site — Netlify scans HTML on deploy.)*
3. Click the form name → **"Form notifications"** → **"Add notification"** → **"Email notification"**.
4. Set **"Email to notify"** = `john@asap-invests.com`.
5. Save. Done — every submission now fires an email to that address.

> **Tip:** Netlify's notification email includes every form field and a direct download link for the uploaded photo. It arrives within seconds of submission.

---

## Customizing Your Netlify URL

After deploy, you can set a custom domain:

- **Free subdomain:** `asap-spotlight.netlify.app` (rename in Site configuration)
- **Custom domain:** If you own `asap-invests.com`, you can point a subdomain like  
  `spotlight.asap-invests.com` → Netlify → Domain management → Add custom domain.

---

## How to Use Each Submission

When a member submits the form, you'll receive an email with:

```
memberName:   Jane Doe
memberEmail:  jane@example.com
location:     Atlanta, GA
hobbies:      Tennis, wine collecting, travel to Italy
yearJoined:   2021
yearsCalc:    3 years
loveAbout:    I love the quality of deal flow and the collaborative spirit of our group.
photo:        [Download link]
```

**To populate the ASAP slide template:** paste the email content to Claude with the message:
> "Populate the ASAP Member Spotlight slide template with this submission."

Claude will map each field to the correct placeholder on the slide.

---

## Free Tier Limits (Netlify)

| Resource | Free limit | ASAP usage |
|----------|-----------|------------|
| Form submissions | 100 / month | ~1–2 / month ✅ |
| File upload size | 10 MB per file | Sufficient for photos ✅ |
| Bandwidth | 100 GB / month | Well within limits ✅ |

---

## Updating the Form

Any push to the GitHub repo auto-deploys to Netlify (continuous deployment is on by default). To update a field label, add a question, or change the design, just edit `index.html` and push.
