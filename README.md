# Central Cyclone GitHub Action

This action runs [Central Cyclone](https://github.com/bjarnerentz/central-cyclone) in a GitHub Actions workflow.

## Usage

```yaml
- name: Run Central Cyclone
  uses: zahlenhelfer/central-cyclone-action@v1
  with:
    config-file: './config.yaml'  # Path to your config file
    extra-args: '--verbose'       # (Optional) Additional arguments
