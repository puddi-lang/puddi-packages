# Official Puddi packages

This repository is the publishing home and catalog for packages maintained by the Puddi project. The catalog tracks each package's release repository and installation command. [Puddi documentation](https://puddi-lang.github.io/puddi-docs/)

## Package catalog

The catalog is awaiting its first official package release.

## Installing a package

In a project with a `pud.toml`, run the `pud add` command from the package's catalog entry. An installation command has this form.

```sh
pud add github.com/puddi-lang/<package-repository>@0.1.0
```

## Publishing a package

1. Publish each independently versioned package in a public repository under `puddi-lang`. Place `pud.toml` and `src/` at its root. Pud resolves package versions from the tags and root manifest of that repository.
2. Tag the release commit with a semantic version such as `v0.1.0`. Use Git dependencies with versions in the published manifest.
3. Add the package to the catalog with its release link, installation command, and supported Puddi version and targets.

## License

This repository is available under either the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE).
