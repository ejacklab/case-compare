# Case Compare

[Open Case Compare](https://ejacklab.github.io/case-compare/).

Change one input. See which decision changes. Case Compare helps you turn two contrasting cases into a testable rule: record a baseline case, copy it, change one input, write a candidate rule, and see where the rule disagrees with the outcomes you expected.

The app is a single static page (`index.html`). Edits stay in your browser's local storage. Nothing is sent anywhere.

`SPEC.md` lists the requirements the app was built against.

## Run it locally

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000/.

## Deployment

Select GitHub Actions as the Pages source. A push to main runs `.github/workflows/pages.yml`, which publishes `index.html` at the site root.

### Preview branch

To try changes on the real site before merging, merge your branch into `preview` and push it:

```sh
git checkout preview && git merge my-branch && git push origin preview
```

The workflow rebuilds the site from main and adds the preview branch's `index.html` at https://ejacklab.github.io/case-compare/preview/. The live app at the root does not change. The preview shares the site's browser storage, so a draft edited in one shows up in the other.

The `preview` branch must contain this workflow file, so branch it from main. Pages deploys only from main, so a push to `preview` triggers a deploy run on main instead of deploying itself.
