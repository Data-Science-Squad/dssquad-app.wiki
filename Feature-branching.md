The app should be hosted on Streamlit Sharing and deployed directly from the main branch of the the `dssquad-app` repository. The main branch is always deployable and should not be used for development. App features (e.g. navigation, graphs, code changes, etc.) should be developed in "feature branches" and merged into the main branch via pull requests. The repo administrator will review the pull request and accept it.

An example workflow to create a feature branch using the latest copy of the main branch as the starting point:

```
git checkout main
git pull origin main
git checkout -b leaflet-map
```

Once you've developed the feature, push the new feature branch using the following:

```
git add --all
git commit -m "created a leaflet map"
git push origin leaflet-map
```

To merge the feature into the main branch, sign in to GitHub and open a Pull Request.
