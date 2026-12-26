# tree-sitter-sage

[![CI](https://github.com/grammar-grove/tree-sitter-sage/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-sage/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for SageMath, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [havarddj/tree-sitter-sage](https://github.com/havarddj/tree-sitter-sage) and detached from its fork network. Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

The grammar follows an older tree-sitter-python and covers the common parts of the Sage preparser:

- Calls written as ranges (`foo(1..3)`) and a `step=` in a range (`[1..10, step=2]`) are errors.
- The augmented XOR operator `^^=` and Python 3.14 template strings (`t"..."`) are errors.
- Indentation deeper than 255 columns is truncated, which can close blocks in the wrong place.
- Long runs of comment lines indented less than their block, and long runs of backslash continuations, parse in
  quadratic time.
- There are no highlight queries.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
