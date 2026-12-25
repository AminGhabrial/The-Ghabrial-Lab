# Ghabrial Lab website

`.gitlab-ci.yml` is only used if you host on GitLab instead; Cloudflare and GitHub ignore it.

A plain HTML and CSS site with no build step. Everything the browser needs is in `public/`:

- `public/index.html`: the whole site (Research, People, Publications, Join us, Contact)
- `public/style.css`: the styles
- `public/favicon.svg`: the tab icon

`.gitlab-ci.yml` tells GitLab Pages to publish `public/` every time you push to the default branch.

## Publish with Cloudflare Pages (recommended)

The site has no build step, so Cloudflare only needs to serve the `public/` folder. The GitHub repository can stay private.

1. Push this folder to a GitHub repository (for example `ghabrial-lab`). It can be private.
2. Sign in to Cloudflare (a free account is enough) and open **Workers & Pages > Create > Pages > Connect to Git**.
3. Allow Cloudflare to read the `ghabrial-lab` repository, then pick it.
4. Build settings: Framework preset **None**, Build command left empty, Build output directory **public**.
5. Save and deploy. The site appears at `https://ghabrial-lab.pages.dev` (or the project name you choose). Every push to `main` updates it.
6. Optional: add your own domain under the project's **Custom domains** tab.

## Publish on GitLab

1. Create a new, empty project on GitLab (for example `ghabrial-lab`).
2. From this folder:

   ```
   git init
   git add .
   git commit -m "Lab website"
   git branch -M main
   git remote add origin git@gitlab.com:YOUR-USERNAME/ghabrial-lab.git
   git push -u origin main
   ```

   If your GitLab is Columbia's own server rather than gitlab.com, use that server's address in the remote.
3. On GitLab, open **Build > Pipelines** and wait for the `pages` job to finish (about a minute).
4. Open **Deploy > Pages** to see the site's address, usually `https://YOUR-USERNAME.gitlab.io/ghabrial-lab/`. You can set who can see it there, and add a custom domain if you have one.

## Edit the site

- Open `public/index.html` in any text editor, change the text, save, commit and push. The site updates after the pipeline runs.
- Spots marked "To fill in" (yellow boxes) need your input: alumni and PI photo. To add a lab member, copy one `<div class="member">` line.
- To add a photo, put it at `public/img/amin.jpg` and replace the `<div class="photo">...</div>` block with `<img class="photo" src="img/amin.jpg" alt="Amin Ghabrial">`.
- To add a paper, copy one `<li>...</li>` line in the Publications section and edit it.
- To preview locally, open `public/index.html` in a browser.

## Check before making it public

- The research text mentions directions that may not be published yet (Rab11 effectors, the male germline clone method, the move toward neurobiology (motor and DA neurons)). Trim anything you'd rather keep quiet.
- The funding line names R01 GM089782 and a current R35 award; check the wording.
- Publications come from a PubMed author search (Ghabrial AS / Ghabrial A) plus the 2021 Vessel Plus paper, which PubMed doesn't index. Two 2018 and 2021 PET imaging papers by a different A. Ghabrial were left out.

## Figures

`public/img/` holds five figure panels cropped from the lab's papers (the front-page diagram is from Song, Eng and Ghabrial 2013) (Francis and Ghabrial 2015; Song, Eng and Ghabrial 2013; Schottenfeld-Roames and Ghabrial 2012; Francis, Burguete and Ghabrial 2022). Each caption on the page credits its paper. To swap one, replace the file with another of the same name, or change the `src` in `index.html`.
