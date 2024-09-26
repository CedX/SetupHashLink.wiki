Set up a specific version of the [HashLink VM](https://hashlink.haxe.org):

```yaml
jobs:
  test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: lix-pm/setup-lix@master
      - uses: cedx/setup-hashlink@v5
        with:
          version: 1.14.0
      - run: hl --version
      - run: lix download
      - run: haxe test.hxml
```
