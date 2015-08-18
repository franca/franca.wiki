## Introduction

On this page you find an overview of the compatibility restrictions between Franca, CommonAPI and IoNAS. This will be extended in future as new versions are released. There might be also more columns in the table, if new Franca-related products and tools show up.

## Compatibility Overview

| Franca  | CommonAPI        | IoNAS (TBD) | Remarks     |
|---------|------------------|--------|-------------|
| 0.8.9   |2.1.6 and earlier |        | (1)         |
| 0.8.10  |2.1.6 and earlier |        | (1)         |
| 0.8.11  |2.1.6 and earlier |        | (1)         |
| 0.9.0   |3.1.1             |        | (1)         |
| 0.9.1   |3.1.2, 3.1.3      |        | (2)         |
| 0.9.2   |                  |        | (3)         |
| 0.10.0  |planned           |        |             |
|---------|------------------|--------|-------------|

### Remarks

1. The _UI Add-Ons_ feature of [Franca 0.9.0 and earlier](https://github.com/franca/franca/wiki/Franca-Quick-Install-Guide#franca-090-and-earlier) depends on GEF4/Zest instead of KIELER.

2. The _UI Add-Ons_ feature is broken in [Franca 0.9.1](https://github.com/franca/franca/wiki/Franca-Quick-Install-Guide#franca-091) and cannot be installed.

3. Caveat: 0.9.2 is _not_ a drop-in replacement for 0.9.1, although the version number indicates this. This is a known issue with 0.9.2. The IDL is still compatible, but some changes in the Java accessor generator for Franca deployment specifications might not compatible to client code written against APIs generated with 0.9.1. In particular, there is no CommonAPI release compatible with 0.9.2.


## Franca versioning scheme

As we are planning to establish Franca as an official Eclipse Foundation project, we are not using the major number of the Franca release currently. Thus, the major number is fixed to 0. This keeps us from using the [Semantic Versioning](http://semver.org) scheme. We increase the minor number when the release contains non-compatible changes. We keep the minor number and increase the patch number when we introduce backwards-compatible changes or provide bug fixes.