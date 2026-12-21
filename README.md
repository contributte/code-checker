![](https://heatbadger.now.sh/github/readme/contributte/code-checker/)

<p align=center>
  <a href="https://github.com/contributte/code-checker/actions"><img src="https://badgen.net/github/checks/contributte/code-checker/master?cache=300"></a>
  <a href="https://coveralls.io/r/contributte/code-checker"><img src="https://badgen.net/coveralls/c/github/contributte/code-checker?cache=300"></a>
  <a href="https://packagist.org/packages/contributte/code-checker"><img src="https://badgen.net/packagist/dm/contributte/code-checker"></a>
  <a href="https://packagist.org/packages/contributte/code-checker"><img src="https://badgen.net/packagist/v/contributte/code-checker"></a>
</p>
<p align=center>
  <a href="https://packagist.org/packages/contributte/code-checker"><img src="https://badgen.net/packagist/php/contributte/code-checker"></a>
  <a href="https://github.com/contributte/code-checker"><img src="https://badgen.net/github/license/contributte/code-checker"></a>
  <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
  <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
  <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

Enhanced code checker based on [nette/code-checker](https://github.com/nette/code-checker), optimized for Contributte coding standards.

## Versions

| State       | Version | Branch   | Nette  | PHP     |
|-------------|---------|----------|--------|---------|
| dev         | `^0.3`  | `master` | `4.0+` | `>=8.2` |
| stable      | `^0.2`  | `master` | `3.1+` | `>=8.1` |

## Installation

To install latest version of `contributte/code-checker` use [Composer](https://getcomposer.org).

```bash
composer require contributte/code-checker
```

## Usage

To run checker, use `vendor/bin/checker` command.

```bash
vendor/bin/checker [options]

Options:
    -d <path>             Folder or file to scan (default: current directory)
    -i | --ignore <mask>  Files to ignore
    -f | --fix            Fixes files
    --no-progress         Do not show progress dots
```

Additional checkers:

- check combination of tabs and spaces in one file

## Development

See [how to contribute](https://contributte.org) to this package. This package is currently maintained by these authors.

<a href="https://github.com/f3l1x">
    <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners.html) **contributte** development team.
Also thank you for using this package.
