Set up your [GitHub Actions](https://docs.github.com/en/actions) workflow with a specific version of the [HashLink VM](https://hashlink.haxe.org).

## Getting started
If you haven't used GitHub Actions before, be sure to check out the [related documentation](https://docs.github.com/en/actions/quickstart), as it explains how to create and configure a workflow.

Setup the HashLink VM in a workflow:

```yaml
steps:
  - uses: cedx/setup-hashlink@v1
  - run: hl --version
```

## Usage
- [Inputs](Inputs)
- [Basic setup](Basic-setup)
- [Matrix setup](Matrix-setup)

> A sample workflow can be found in this [workflow.yaml](https://github.com/cedx/setup-hashlink/blob/main/.github/workflows/main.yaml) file.

## See also
- [Learn GitHub Actions](https://docs.github.com/en/actions/learn-github-actions)
- [GitHub marketplace](https://github.com/marketplace/actions/setup-hashlink-vm)
- [API reference](https://cedx.github.io/setup-hashlink)
- [Code coverage](https://coveralls.io/github/cedx/setup-hashlink)