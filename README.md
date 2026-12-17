# Michail A. Makridis — academic website

Static academic profile built with Hugo and the minimalist Pascal Michaillat academic website template. Dark PaperMod theme; published with GitHub Actions.

## Staging

- Repository: https://github.com/MichalisMak/michailmakridis.com
- Development branch: `site/michail-profile`
- Pages preview: https://michalismak.github.io/michailmakridis.com/

The custom domain and DNS are intentionally not configured. Google Sites remains live. Review the staging site before merging to `main` or changing domain settings.

## Updating the website in GitHub

1. Open the repository and switch the branch selector to `site/michail-profile` while reviewing; use `main` after approval.
2. Edit Markdown files in `content/`: `about.md`, `experience.md`, `research.md`, `publications.md`, `service.md`, `contact.md` and `cv.md`.
3. Edit `config.yml` for the title, navigation, links, theme and portrait path.
4. Replace `static/Michail_Makridis_CV.pdf` when the CV changes (keep the same filename for its link). Replace `static/makridis.jpeg` for a new portrait.
5. Click **Commit changes**. To refresh the staging preview, open **Actions → Deploy Hugo site to Pages → Run workflow**, select `site/michail-profile`, then click **Run workflow**. After review and merge, pushes to `main` deploy automatically. Check the Actions tab if a build fails.

## Local editing (optional)

Install Hugo and GitHub Desktop, clone the repository, check out the branch to edit, then run `hugo server` in the repository folder. Open the local URL printed by Hugo. Commit and push your edits when ready.

## Custom domain migration — only after approval

1. Merge the reviewed site branch into `main` and verify its GitHub Pages deployment.
2. In GitHub, open **Settings → Pages** and enter `www.michailmakridis.com` as the custom domain. Enable **Enforce HTTPS** after DNS verification.
3. At the domain DNS provider, add a CNAME record for `www` pointing to `MichalisMak.github.io`.
4. If desired, configure the apex domain `michailmakridis.com` to redirect to www using the registrar’s current GitHub Pages instructions. Keep existing Google Sites records until the GitHub site and HTTPS certificate are verified.
5. Verify the custom domain before retiring Google Sites. Do not change DNS during staging.

## Content notes

The current role is Research Programme Agent, PE6 – Computer Science and Informatics, ERCEA, supplied directly by Michail. ETH Zürich and JRC are historical roles. Project and service details are summarized from the public site and CV and should be checked before merging to main.
