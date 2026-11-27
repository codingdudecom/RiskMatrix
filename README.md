# Risk Matrix Guide

A static guide to building a risk matrix, comparing 3×3, 4×4, and 5×5 scoring models, and using risk ratings in governance, risk, and compliance. One supplier outage scenario runs through all three examples. The guide links to the [RiskRhino Risk Score Matrix](https://riskrhino.com/risk-score-matrix).

## Preview locally

Open `index.html` in a browser. The site uses plain HTML and CSS. It has no dependencies or build step.

To preview over HTTP, run this from the project folder and visit `http://localhost:8000/`.

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

## Publish manually on GitHub Pages

1. Create an empty **public** repository named `RiskMatrix` under `codingdudecom`.
2. From the local project folder, initialize Git if needed, commit the site and README, then push to `main`.

   ```sh
   git init -b main
   git add index.html styles.css README.md .nojekyll
   git commit -m "Add risk matrix guide"
   git remote add origin https://github.com/codingdudecom/RiskMatrix.git
   git push -u origin main
   ```

   Skip the initialization, commit, or remote command if that step is already complete.

3. In the repository, open **Settings → Pages**. Select **Deploy from a branch**, choose **main** and **/ (root)**, and save.
4. After deployment succeeds, open the published guide at [codingdudecom.github.io/RiskMatrix](https://codingdudecom.github.io/RiskMatrix/).

The stylesheet uses a relative path so the site works under the repository subdirectory. GitHub Pages serves these static files directly because the repository includes `.nojekyll`.

[GitHub Pages publishing source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
