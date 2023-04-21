To avoid dependabot updating from a major version (eg v2) to a minor/patch update that should be included, use the following config:

```yml
version: 2
updates:
  - package-ecosystem: terraform
    directory: /
    schedule:
      interval: daily
    ignore:
      - dependency-name: "*"
        update-types:
          - "version-update:semver-patch"
          - "version-update:semver-minor"
```

