The app is hosted on Streamlit Sharing and deployed directly from the `main` (production) and `develop` (development) branches. hese branches should always be deployable and new application features are not pushed to these branches directly. App features (e.g. navigation, graphs, code changes, etc.) should be developed in "feature branches" and merged (upon review) first into the develop branch for testing and then the main branch for production. Merging is done via Pull Requests followed by approved by an administrator.

An example feature branching workflow:

### Pull the current state of the remote develop branch

```
cd dssquad-app
git checkout develop
git pull origin develop
```

### Checkout a feature branch

```
git checkout -b date-range-slider
```

### Commit files and push the feature branch

```
git add --all
git commit -m "Updated the UI with a date range slider"
git push origin date-range-slider
```

### Submit Pull Request to merge feature branch into develop branch

https://github.com/Data-Science-Squad/dssquad-website/wiki/Creating-a-Pull-Request

To merge the feature branch into the `develop` branch, sign in to GitHub and open a Pull Request.