# Repo insights

One HTML page that shows live GitHub analytics for your repositories: page views, clones, referrers, popular pages, stars, forks and release downloads, plus a side-by-side comparison of repos.

- **Live:** https://qadirsuh.github.io/github-repo-insights/
- **Local:** open `index.html` in a browser. No build step and no server.

It calls the GitHub API straight from your browser. Traffic data needs a read-only token: create a [fine-grained token](https://github.com/settings/personal-access-tokens/new) with **Administration → Read-only** on the repos you want, paste it into the page, and press Refresh. The token is kept only in that browser's local storage and is sent only to `api.github.com`. Without a token the page shows public numbers only.

GitHub keeps only 14 days of traffic. Each visit saves the daily numbers in your browser, so ranges longer than 14 days (the default is the last 30 days) fill in the more often you open the page. Days with nothing saved show in grey.
