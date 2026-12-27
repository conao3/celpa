<p align="center"><a href="https://celpa.conao3.com/"><img src="https://raw.githubusercontent.com/conao3/files/master/blob/headers/png/celpa.png" alt="CELPA"></a></p>
<p align="center"><a href="https://github.com/conao3/celpa/actions/workflows/test.yml"><img src="https://github.com/conao3/celpa/actions/workflows/test.yml/badge.svg?branch=master" alt="CI"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/celpa" alt="License: GPL-3.0"></a> <a href="https://github.com/conao3/celpa/stargazers"><img src="https://img.shields.io/github/stars/conao3/celpa?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick start</a> | <a href="#recipes-and-building">Recipes and building</a> | <a href="#documentation">Documentation</a> | <a href="#license">License</a></p>
<h1>celpa</h1>

Distributing personal or experimental Emacs Lisp packages through `package.el` usually requires manual tarball packaging and `archive-contents` maintenance. CELPA ([celpa.conao3.com](https://celpa.conao3.com/)) is a `package.el`-compatible Emacs Lisp package archive built automatically from declarative recipes under `recipes/`. Powered by `package-build` and Docker services under `docker/`, it compiles and publishes packages directly from upstream repositories.

## Quick start

CELPA is a package archive that you add to `package-archives` in your `init.el`:

```elisp
(require 'package)
(add-to-list 'package-archives
             '("celpa" . "https://celpa.conao3.com/packages/") t)
(package-initialize)
```

Refresh package metadata and install packages from CELPA like any other archive:

```elisp
(package-refresh-contents)
(package-install 'your-package-name)
```

With `leaf` or `use-package`, you can pin a package to the `celpa` archive:

```elisp
;; with use-package
(use-package your-package-name
  :ensure t
  :pin celpa)
```

## Recipes and building

### Before: manual packaging

Maintaining a personal `package.el` repository by hand means bumping version headers, generating tarballs, writing `-pkg.el` descriptors, and regenerating `archive-contents` after every commit.

### After: declarative recipe and `make`

Add a recipe file under `recipes/` pointing at the upstream repository:

```elisp
;; recipes/example-pkg
(example-pkg
 :fetcher github
 :repo "conao3/example-pkg.el")
```

Build a single recipe or the entire archive locally:

```bash
# Build one package from its recipe
make recipes/example-pkg

# Build all recipes in the archive
make all
```

### Repository layout

| Path | Role |
| --- | --- |
| `recipes/` | Declarative `package-build` recipes for hosted packages |
| `package-build/` | Builder generating tarballs, single-file packages, and `archive-contents` |
| `docker/` | Container definitions and automated build services |
| `html/` | Static web frontend published at [celpa.conao3.com](https://celpa.conao3.com/) |

## Documentation

- [docs/reference.md](docs/reference.md): Full recipe format, recipe examples, build scripts, `package-build` API, and archive configuration.
- [CONTRIBUTING.org](CONTRIBUTING.org): How to submit, test, and update recipes.
- [html/DEVELOPING.md](html/DEVELOPING.md): Local setup for developing the web frontend.

## License

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
