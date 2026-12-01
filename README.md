# The Bookbinder website: setup guide

Everything in this folder is the finished site. It is plain HTML and CSS, so there is nothing to install or pay for.

Confirm these:
The site only uses facts from the two presentations. Please get a yes on each of these first:
 - Art style: The pitch deck says "realism and historical accuracy"; the other one says "more stylized and painterly". I avoided both to be safe but would like to put something in about it.
 - RRight now the site uses free Google Fonts. The two font files you were given (Wonderia, Caroni) I didn't use on the site because I couldn't find their web-use license and figured this would be safer.


Add the social links (when ALL of the accounts exist!!!)
Open `index.html` and Replace each `REPLACE`, delete the word `hidden` from `<section id="follow" ... hidden>` and from the Follow link in the menu, then commit.

*** Moving to a custom address later ***
The site uses relative links, so NOTHING in the files changes when adding the real domain to the site!
1. Buy the domain, then in the repository open **Settings > Pages > Custom domain**, type/paste it, and click Save.
2. At the company where you bought the domain, open DNS settings and add:
   - a **CNAME** record: name `www`, value `emshilosky.github.io`
   - for the bare domain (no www), four **A** records pointing to GitHub's Pages addresses. Copy these from GitHub's "Managing a custom domain for your GitHub Pages site" help page, because they can change.
3. Back in Settings > Pages, tick **Enforce HTTPS** once it becomes available (it can take some time so plan for a day).
4. In `index.html`, find the comment about `og:image`, add those two lines with your real address, and commit. This makes link previews on social media show the game art.
