# horserr templates

This repository is the catalog and development workspace for my templates.

## Repository policy

Each Copier project template is maintained in its own Git repository. This keeps
its releases, tags, update history, and Copier answers independent from the
other templates. Do not add new Copier templates as subdirectories here.

This repository is not the distribution endpoint for those Copier templates. A
catalog or documentation page can link to each template repository instead.

## Standalone Dev Container templates

Each Dev Container template has its own repository and is included here as a
maintainer convenience submodule:

- [`base`](templates/base/) ([repository](https://github.com/horserr/template-base))
- [`latex`](templates/latex/) ([repository](https://github.com/horserr/template-latex))
- [`python`](templates/python/) ([repository](https://github.com/horserr/template-python))

These follow the [Dev Container Template specification](https://containers.dev/implementors/templates/).
Use `git clone --recurse-submodules` for a complete checkout, or initialize
existing clones with `git submodule update --init --recursive`. The submodules
are not the user-facing distribution; use the individual repositories for
publishing and consuming templates.

New Copier project templates should follow the same one-template-per-repository
rule, for example Docker, Docker Compose, and Python with `uv`, Ruff, and
Pyrefly.

## References

- [Copier documentation](https://copier.readthedocs.io/)
- [Dev Container templates](https://containers.dev/templates)
- [Prebuilt Dev Container images](https://github.com/devcontainers/images)
