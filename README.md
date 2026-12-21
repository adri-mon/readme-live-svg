# readme-live-svg
![Live Repository Card](./assets/overview.svg)
# README Live SVG

Auto-generated dark-mode stats card for your GitHub repository README—powered by GitHub Actions with zero external servers.

![Live Repository Card](./assets/overview.svg)

## How to Use

### Option 1: Use as a Reusable GitHub Action

1. In your repository, go to **Settings → Actions → General → Workflow permissions**, select **Read and write permissions**, and save.
2. Create `.github/workflows/readme-card.yml` with the following:

```yaml
name: Update README Card

on:
  schedule:
    - cron: "0 2 * * *" # Daily at 02:00 UTC
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: adri-mon/readme-live-svg@main
        with:
          output-path: "assets/overview.svg"

      - name: Commit updated SVG
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add assets/overview.svg
          if git diff --staged --quiet; then
            echo "No changes to commit."
          else
            git commit -m "chore: refresh README live SVG"
            git push
          fi
