# Go CFN Raw

A lightweight Go library for working with raw AWS CloudFormation templates.

> ⚠️ **Status: early/experimental.** This is a personal learning project and is not production-ready. APIs may change without notice.

## Why

[goformation](https://github.com/awslabs/goformation) offered a nice way to work with CloudFormation templates in Go, but the project appears to have lost momentum. `gocfn-raw` is my attempt to explore the same problem space.

## Installation

```shell
go get github.com/nez-nix/gocfn-raw
```

## Usage

```go
package main

import (
    "fmt"
    cfn "github.com/nez.nix/gocfn-raw"
)

func main() {
    // example usage goes here
    fmt.Println(cfn.Version)
}
```
