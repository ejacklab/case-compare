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

Select GitHub Actions as the Pages source. A push to main runs `.github/workflows/pages.yml`, which publishes `index.html`.
