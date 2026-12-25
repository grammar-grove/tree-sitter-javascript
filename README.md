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

- An invalid escape in a tagged template (`` tag`\xq` ``) is an `ERROR`: the grammar does not tell tagged templates from
  untagged ones.
- A line starting with `(` after an assignment whose value is an arrow function with a block body continues it as a
  call instead of taking an inserted semicolon.
- A block that holds only a labelled statement, such as `if (a) { b: 'c' }`, is read as an object.
- `await` and `yield` are not tracked per function kind, so `await /re/g` may parse as a division.
- Some early errors are accepted, such as `export default let a = 1`.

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
