# Installation

There are multiple ways for you to install the Monday binary:

### Homebrew (macOS)

```bash
$ brew install eko/homebrew-tap/monday
```

## Download binary

Alternatively, you can download the latest version of the binary built for your OS and architecture here:

* Architecture **i386** [
    [Darwin](https://github.com/eko/monday/releases/latest/download/monday-darwin-386) /
    [Linux](https://github.com/eko/monday/releases/latest/download/monday-linux-386)
]
* Architecture **amd64** [
    [Darwin](https://github.com/eko/monday/releases/latest/download/monday-darwin-amd64) /
    [Linux](https://github.com/eko/monday/releases/latest/download/monday-linux-amd64)
]
* Architecture **arm** [
    [Linux](https://github.com/eko/it/releases/latest/download/monday-linux-arm)
]

## From sources

Or, lastly, you can download and build it from the sources. You have to retrieve the project sources by using one of the following way:

```bash
$ go get -u github.com/eko/monday
# or
$ git clone https://github.com/eko/monday.git
```

Install the needed vendors:

```
$ GO111MODULE=on go mod vendor
```

Then, build the binary using the available target in Makefile:
```bash
$ make build
```

# Upgrade

In order to upgrade, you can download and replace the latest binary or just use the built-in upgrade command:

```bash
$ monday upgrade
```

This will bring you to the latest available version