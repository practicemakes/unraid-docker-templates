# Unraid Docker Templates

## What This Repo Is

An Unraid Community Applications (CA) template repository for Practice Makes Docker containers. Unraid reads XML template files from this repo to populate the "Add Container" UI in the Docker tab.

## How Unraid XML Templates Work

- Each container gets one XML file at the repo root (e.g. `health-monitor-docker.xml`).
- Templates use the **Container v2** schema (`<Container version="2">`).
- Unraid CA indexes repos by scanning for `*.xml` files at the root level.
- Key elements:
  - `<Repository>` — Full image reference (registry/org/image:tag).
  - `<Config>` — Each Config entry becomes a field in the Unraid UI. The `Type` attribute controls whether it renders as an env var (`Variable`), path mount (`Path`), port mapping (`Port`), or device (`Device`).
  - `<Config Mask="true">` — Hides the value in the UI (use for secrets/API keys).
  - `<Config Required="true">` — Marks the field as required.
  - `<Icon>` — Raw GitHub URL to a PNG in `images/`. CA caches these.
  - `<Category>` — Colon-separated categories for CA search/filtering.
  - `<TemplateURL>` — Raw GitHub URL to the XML file itself (used for update checks).

## Adding a New Template

1. Create `<container-name>.xml` at the repo root following the v2 schema.
2. Add an icon PNG to `images/<container-name>.png` (96x96 or 128x128 recommended).
3. Update `README.md` with the new template in the table.
4. Ensure all XML is well-formed — Unraid's parser will silently skip malformed templates.

## Conventions

- Image references use `ghcr.io/practicemakes/<image>:latest`.
- Appdata paths default to `/mnt/user/appdata/<container-name>/`.
- All templates set `<Shell>sh</Shell>` and `<Privileged>false</Privileged>`.
- Support links point to the source repo's GitHub Issues page.
