# Publishing this repository with GitHub Desktop

This folder is ready to publish as it is. It contains no data files, no absolute paths, no
credentials and no personal details from the input layers.

## 1. Put the folder where you keep your repositories

Unzip `guadalupe-datacenter-siting.zip`, for example into `Documents\GitHub\`, so that you have
`Documents\GitHub\guadalupe-datacenter-siting\README.md`.

## 2. Turn it into a repository

1. Open **GitHub Desktop** and sign in to your GitHub account.
2. Choose **File → Add local repository…** and select the `guadalupe-datacenter-siting` folder.
3. GitHub Desktop reports that the folder is not a Git repository. Click **create a repository**.
4. In the dialog, keep the name `guadalupe-datacenter-siting`. Leave **Git ignore** as *None* and
   **License** as *None*: both files are already in the folder. Click **Create repository**.

GitHub Desktop makes the first commit for you. The `.gitignore` keeps everything in
`Input_data/`, `Output_data/` and `Output_Figures/` out of the repository except the folder
placeholders and the data guide, so you can keep working with your real data in the same folder
without it ever being uploaded.

## 3. Publish

1. Click **Publish repository** in the top bar.
2. Untick **Keep this code private** if you want the repository public.
3. Click **Publish repository**.

## 4. Turn on the homepage (optional)

1. On github.com, open the repository and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
3. Choose branch `main` and folder `/docs`, then **Save**.

After a minute or two the homepage is live at
`https://<your-username>.github.io/guadalupe-datacenter-siting/`. Its buttons point to your
repository automatically.

## 5. Later changes

Edit files in the folder, return to GitHub Desktop, write a short summary in the bottom-left
box, click **Commit to main**, then **Push origin**.

## Before you publish: a quick check

- [ ] `Input_data/`, `Output_data/` and `Output_Figures/` show no data files in GitHub Desktop's
      *Changes* list.
- [ ] The README citation and author details read as you want them.
- [ ] You are content for the summary tables in `results/` and the figures in `docs/figures/`
      to be public.
