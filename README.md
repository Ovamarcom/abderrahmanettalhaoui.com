# abderrahmanettalhaoui.com

Source for my personal site, [abderrahmanettalhaoui.com](https://abderrahmanettalhaoui.com).

This repository is the public home for that source. It is built and run from my machine; the code lands here with the first push to `main`.

## Status

Empty on purpose apart from this file, waiting for the first push.

## Push an existing local folder

If the folder is already a git repository with commits:

```bash
git remote add origin https://github.com/Ovamarcom/abderrahmanettalhaoui.com.git
git branch -M main
git push -u origin main
```

If it is not a repository yet:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Ovamarcom/abderrahmanettalhaoui.com.git
git push -u origin main
```

Before the first push, keep secrets and build output out of the repository: `.env`, `.env.local`, `node_modules/` and any build directory belong in `.gitignore`.
