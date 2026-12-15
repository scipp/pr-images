# pr-images

Images embedded in issues and pull requests of scipp repositories.
This is not a project: nothing here is built, released or reviewed.

## Layout

```
<repo>/<issue-or-PR-number>/<name>.png
```

For example `essapps/385/table-view.png`.

## Uploading

No clone is needed. The Contents API commits one file and returns the commit:

```bash
gh api -X PUT repos/scipp/pr-images/contents/essapps/385/table-view.png \
  -f message="essapps#385: table view" \
  -f content="$(base64 -w0 table-view.png)" \
  --jq .commit.sha
```

Embed the image by that commit, so the link keeps working if files move later:

```markdown
![table view](https://github.com/scipp/pr-images/blob/<sha>/essapps/385/table-view.png?raw=true)
```

Do not rewrite the history of this repository: it breaks every embedded image.
