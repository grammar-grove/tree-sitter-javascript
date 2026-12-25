# tree-sitter-javascript

[![CI](https://github.com/grammar-grove/tree-sitter-javascript/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-javascript/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for JavaScript and JSX, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter/tree-sitter-javascript](https://github.com/tree-sitter/tree-sitter-javascript) and detached from its fork network. Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

These are parsed differently from the ECMAScript specification:

- A `{` that could open a block or an object is read as an object, so `if (a) { b: 'c' }` holds an object. This is
  upstream's choice, which lets JSON-like input parse; changing it would change trees that consumers rely on.
- `await` and `yield` are not tracked per function kind, so `await (x)` is an `await_expression` even where `await` is
  an ordinary name. Tracking them means a second copy of the expression rules for each kind of function.
- Early errors are accepted, such as `export default let a = 1` or an invalid assignment target.

`tree-sitter-typescript` vendors `grammar.js`, so node and rule names here are part of its interface.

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
