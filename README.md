# The Bookbinder website: setup guide

Everything in this folder is the finished site. It is plain HTML and CSS, so there is nothing to install or pay for.

## Before you publish: confirm these with the team
The site only uses facts from the two presentations. Please get a yes on each of these first:
1. **Names and roles** of all six people are fine to show publicly (the site uses initials, no photos).
2. **Studio name and copyright line:** "Tabby Stripe Studios", 2026.
3. **Art style.** The pitch deck says "realism and historical accuracy"; the October deck says "more stylized and painterly". The site avoids both claims. Ask which wording they want.
4. **Fonts.** The site uses free Google Fonts. The two font files you were given (Wonderia, Caroni) were not used on the site because their web-use license is unknown.
5. **Game details that are still planned,** not done: Steam release, voice acting, music. The site says "planned" for each.
6. **Social links.** The "Follow" section is hidden until you have real account links (see below).

## Step 1: Put it on GitHub (free)
1. Make a free account at github.com.
2. Click **New repository**. Name it `the-bookbinder`, set it to **Public**, and create it.
3. Click **Add file > Upload files**, drag in **everything inside this folder** (index.html must sit at the top level, not inside another folder), and click **Commit changes**.

## Step 2: Turn the site on
1. In the repository, open **Settings > Pages**.
2. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and **/ (root)**, then **Save**.
3. Wait a few minutes. Your site will be live at `https://YOUR-USERNAME.github.io/the-bookbinder/`.

## Step 3: Add the social links (when the accounts exist)
Open `index.html` and edit it (the pencil icon on GitHub). Replace each `REPLACE-WITH-REAL-LINK`, delete the word `hidden` from `<section id="follow" ... hidden>` and from the Follow link in the menu, then commit.

## Moving to a custom address later
The site uses relative links, so **nothing in the files changes** when you add a domain.
1. Buy the domain, then in the repository open **Settings > Pages > Custom domain**, type it, and **Save**.
2. At the company where you bought the domain, open DNS settings and add:
   - a **CNAME** record: name `www`, value `YOUR-USERNAME.github.io`
   - for the bare domain (no www), four **A** records pointing to GitHub's Pages addresses. Copy these from GitHub's "Managing a custom domain for your GitHub Pages site" help page, because they can change.
3. Back in Settings > Pages, tick **Enforce HTTPS** once it becomes available (it can take up to a day).
4. In `index.html`, find the comment about `og:image`, add those two lines with your real address, and commit. This makes link previews on social media show the game art.
