## Requirements
Fully functional go installation. If in doubt check your installation by running `go env`.   
Make sure that the variable `$GOPATH` is set (e.g. to `~/go`).

## Installation
1. Get the sources and update all its dependencies (`-u`).

`go get -u go install github.com/thannaske/hetzner-cloud-ansible-inventory`

2. Build and install the resulting binary to `$GOPATH/bin/hcloud-ansible-inv`.

`go install github.com/thannaske/hetzner-cloud-ansible-inventory/cmd/hcloud-ansible-inv`

If you want to update your installation just follow these two steps again.

## Make binary globally available
Unless you have added `$GOPATH/bin` to your `$PATH` you need to make the binary globally available in order to use it without typing the whole path to your `$GOPATH/bin` folder all the time. To do so you could soft-link the binary to a directory that is within your `$PATH`.

`ln -s $GOPATH/bin/hcloud-ansible-inv /usr/bin/hcloud-ansible-inv`