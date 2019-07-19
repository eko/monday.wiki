# Installation

There are multiple ways for you to install the Monday binary:

## One-liner

The much simpler is the one-liner way: a shell script will download the right binary for you and put it in `/usr/local/bin` in order to be executable.

You just have to run the following command on your terminal:

```bash
$ curl https://composieux.fr/getmonday.sh | sh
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