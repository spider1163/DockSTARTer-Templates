# DockSTARTer-Templates

App templates that DockSTARTer and DockSTARTer2 merge into a Docker Compose project. There is no application code: each `.apps/<appname>/` folder is one app, split into small Compose fragments, variable files and docs.

`.github/CONTRIBUTING.md` is the source of truth for the template format. Read it before you add an app, add an image variant, or create any file type the app doesn't have yet. This file only holds what it leaves out.

## Searching

`.apps/` is a hidden folder, so `rg` and many globs skip it silently and report no matches. Use `rg --hidden <pattern> .` or name `.apps` in the path.

## Editing templates

- **Placeholders are literal.** `<__instance>`, `<__INSTANCE>` and `<__Instance>` stay as written; DockSTARTer fills them in. Copy the casing from the same kind of file in another app.
- **`?` depends on the file.** In `.yml` files write `${VAR?}`, so Compose fails on an unset variable. The `DEVICE_DEV<n>` variables in `.devices.yml` are optional and go without `?`. In `.folders` files write `${VAR}`.
- **Start from a model.** `.apps/.TEMPLATE` for a new app, `.apps/radarr` for image variants, `.apps/immich` for several containers, `.apps/plex` for devices, `.apps/prometheus` for config files.

### Files that change together

| When you change | Also change |
| --- | --- |
| An unsuffixed file that has variants (`radarr.yml`) | The default variant's copy (`radarr-lsio.yml`), byte for byte |
| An image | `.x86_64.yml`, `.aarch64.yml`, their variant copies, the `IMAGE_SOURCE` options in `.meta.toml` if the app has variants, and the image table in `README.md` |
| A container port | `.ports.yml`, the `PORT_<n>` variable in `.env`, and `.migrate` |
| A variable's name | `.env` or `.env.app.<appname>`, every `.yml` that uses it, `.meta.toml`, `README.md`, and a line in `.migrate` |
| The description | `.labels.yml` and `.meta.toml` |
| The display name | `.labels.yml`, `.meta.toml` and the `README.md` title |

Descriptions are plain text in `.labels.yml`. In `.meta.toml` the same text may carry style tags: `{{|App|}}Radarr{{[-]}}`.

Users already have these variables in their own `.env`. A rename without a `.migrate` line loses their setting. Each line has the new name first, then the old names separated by `|`: `NEW_NAME  OLD_NAME|OLDER_NAME`.

### Deprecating an app

Keep the folder. Follow `.apps/overseerr`: set the `deprecated` label to `"true"`, set the description to `(DEPRECATED) Use <replacement>`, or `(DEPRECATED) No replacement` if there is none, in `.labels.yml` and `.meta.toml`, and add the `status: deprecated` front matter and a dated notice to `README.md`.

## Checks

Run all of these from the repository root before calling a change done. CI runs the same checks, plus `editorconfig-checker`.

```bash
(
  failed=0
  for check in image_variants meta_toml folders readme_images; do
    python3 ".github/scripts/check_${check}.py" .apps || { echo "FAILED: ${check}"; failed=1; }
  done
  yamllint . || failed=1 # CI uses 1.37.0
  npx -y markdownlint-cli2@0.25.0 "**/*.md" || failed=1
  exit "${failed}"
)
```

Format the YAML files you touched with `npx prettier --write <files>`. CI doesn't check this, and a few existing files don't conform: leave those out of unrelated changes.

These checks don't start a container. Testing an app needs DockSTARTer2 (`ds2`), as described in `.github/CONTRIBUTING.md`; say so when you couldn't do it.

## Pull requests

Upstream is `GhostWriters/DockSTARTer-Templates`, branch `main`. Fill in `.github/PULL_REQUEST_TEMPLATE.md`.
